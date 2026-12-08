<script lang="ts">
  import {
    SvelteFlow,
    useSvelteFlow,
    Background,
    Controls,
    MiniMap,
    Panel,
    type ColorMode,
    type OnConnectEnd,
    type NodeTargetEventWithPointer,
    type Node,
    type Edge,
  } from "@xyflow/svelte";
  import "@xyflow/svelte/dist/style.css";

  import {
    edgeDefaults,
    Graph,
    type NodeData,
    getNodesById,
    displayStateToGraph,
    addDefaultsToEdge,
    nodeDataToNode,
    DEFAULT_GRAPH_TITLE,
    MIN_FONT_SIZE,
    FONT_SCALE,
    PADDING_SCALE,
    MIN_PADDING,
  } from "./graph";
  import CustomNode from "./CustomNode.svelte";
  import NodeEditModal from "./NodeEditModal.svelte";
  import { saveGraphToLocalStorage, loadGraphFromLocalStorage, undo, redo, getUndoRedoState } from "./save-load";
  import { addPositions, subPositions, getBoundingRect, getNodeRectLocalCoordinates } from "./math";
  import { getNodeLabelElement } from "./nodeElements";
  import { getHighestNumericId, isNil, slugify } from "./util";
  import { globals } from "./App.svelte";
  import { zstdReady, compress, decompress } from "./zstd";
  const FOCUSED_NODE_ID_KEY = "focused";
  const { deleteElements, screenToFlowPosition, getIntersectingNodes, updateNode, getZoom, getNodesBounds, fitView } =
    useSvelteFlow();

  let colorMode: ColorMode = $state("dark");
  const nodeTypes = { custom: CustomNode };

  //backend graph - source of truth
  let graph = $state.raw<Graph>(loadGraphFromLocalStorage());
  let focusedNodeId = $state.raw<string | null>(localStorage.getItem(FOCUSED_NODE_ID_KEY) ?? null);
  //number used and incremented when new node generated
  let nextNodeId: number = getHighestNumericId(graph.nodes) + 1;
  const getId = () => `${nextNodeId++}`;

  //frontend graph - what is displayed by svelteflow
  let displayState = graph.getDisplayState(focusedNodeId);
  console.log("graph", graph);
  console.log("displayState", displayState);

  //NOTE: do not directly modify this state. it gets refreshed in the refresh() function based on the value of graph
  let nodes = $state.raw<Node[]>(displayState.nodes);
  let edges = $state.raw<Edge[]>(displayState.edges);
  let title = $state.raw<string>(displayState.title);
  let subtitle = $state.raw<string>(displayState.description);
  let undoRedoState = $state.raw(getUndoRedoState());

  let hoveredNodeId: string | null = null;
  let editingNodeId = $state<string | null>(null);
  type ImportMode = "replace" | "merge" | "as-node";
  let importMode = $state<ImportMode>("replace");
  let compressOnSave = $state(true);
  let fileInput: HTMLInputElement; // for “Load” dialog

  // enter file selection for load
  const triggerLoad = () => {
    fileInput.click();
  };

  //save graph to local storage and refresh display
  const refresh = async (shouldSave: boolean = true) => {
    console.log("refresh");
    //TODO why is top-level node still being displayed?
    if (shouldSave) {
      saveGraphToLocalStorage(graph);
    }
    const selectedNodes = {};
    const hoveredNodes = {};
    for (const node of nodes) {
      if (node.selected) {
        selectedNodes[node.id] = true;
      }
    }
    await deleteElements(displayState);
    displayState = graph.getDisplayState(focusedNodeId);
    console.log(graph);
    console.log("displayState", displayState);
    nodes = displayState.nodes;
    edges = displayState.edges;
    title = displayState.title;
    subtitle = displayState.description;
    undoRedoState = getUndoRedoState();
    for (const selectedNodeId in selectedNodes) {
      updateNode(selectedNodeId, { selected: true });
    }
    if (hoveredNodeId) {
      updateNode(hoveredNodeId, { class: "force-hovered" });
    }
  };

  const setGraph = (newGraph: Graph) => {
    graph = newGraph;
    nextNodeId = getHighestNumericId(graph.nodes) + 1;
    // focusedNodeId = null;
    globals.graph = graph;
  };
  const loadGraphFromFile = async (event) => {
    const [file] = event.target.files;
    if (!file) return;

    try {
      let text: string;
      if (file.name.endsWith(".zst")) {
        await zstdReady;
        const buf = new Uint8Array(await file.arrayBuffer());
        text = new TextDecoder().decode(decompress(buf));
      } else {
        text = await file.text();
      }
      let data = JSON.parse(text);
      if (data.nodes.length > 0 && isNil(data.nodes[0]?.children)) {
        //old format
        data = displayStateToGraph(data);
      }
      const importedGraph = new Graph(data.nodes, data.edges, data?.title ?? DEFAULT_GRAPH_TITLE);

      if (importMode === "replace") {
        setGraph(importedGraph);
        setFocusedNode(null);
        await refresh().then(() => fitView());
      } else if (importMode === "merge") {
        graph.addGraphAtNode(importedGraph, null);
        nextNodeId = getHighestNumericId(graph.nodes) + 1;
        await refresh();
      } else if (importMode === "as-node") {
        const id = getId();
        const newNode: NodeData = {
          id,
          children: [],
          label: importedGraph.title,
          completed: false,
          size: { width: 150, height: 36 },
          position: { x: 0, y: 0 },
          backgroundColor: "#111",
        };
        graph.addNode(newNode, null);
        graph.addGraphAtNode(importedGraph, id);
        nextNodeId = getHighestNumericId(graph.nodes) + 1;
        await refresh(false);
        await new Promise<void>((r) => requestAnimationFrame(() => requestAnimationFrame(() => r())));
        resizeNodeToEncapsulateChildren(id, {});
        await refresh();
      }
    } catch (err) {
      console.error("Failed to load/parse JSON", err);
    } finally {
      // reset so the same file can be re-selected later if desired
      event.target.value = "";
    }
  };

  //TODO: when calling, use project name for filename
  const saveObjToFile = async (stateObj: any, filename: string = "graph-project.json") => {
    const json = JSON.stringify(stateObj);
    let blob: Blob;
    if (compressOnSave) {
      await zstdReady;
      const compressed = compress(new TextEncoder().encode(json), 3);
      blob = new Blob([compressed], { type: "application/octet-stream" });
      if (!filename.endsWith(".zst")) filename += ".zst";
    } else {
      blob = new Blob([json], { type: "application/json" });
    }
    const url = URL.createObjectURL(blob);
    const tempLink = document.createElement("a");

    tempLink.download = filename;
    tempLink.href = url;
    document.body.appendChild(tempLink);
    tempLink.click();

    // cleanup
    document.body.removeChild(tempLink);
    URL.revokeObjectURL(url);
  };
  //TODO: default to focusedNodeId rather than undefined
  const getParentNodeId = (clientX, clientY, ignoreNodeId = null) => {
    // project the screen coordinates to pane coordinates
    const position = screenToFlowPosition({
      x: clientX,
      y: clientY,
    });
    //parent = find lowest node containing selected position in pane coords
    const epsilon = 0.00001;
    const posRect = {
      ...position,
      width: epsilon,
      height: epsilon,
    };
    const nodesHitByCursor = getIntersectingNodes(posRect);
    let parent = focusedNodeId;
    //lowest node has no children among these nodes
    //TODO: O(n^2) cringe
    for (const node of nodesHitByCursor) {
      if (node.id === ignoreNodeId) {
        continue;
      }
      let hasChild = false;
      for (const other of nodesHitByCursor) {
        if (other.id === ignoreNodeId) {
          continue;
        }
        if (other?.parentId && other?.parentId === node.id) {
          //node has a child
          hasChild = true;
          break;
        }
      }
      if (!hasChild) {
        parent = node.id;
        break;
      }
    }
    return parent;
  };
  //flowPosition in global (flow) coordinates to coordinates of node with id nodeId
  const flowToLocalPosition = (flowPosition, nodeId) => {
    const nodesById = getNodesById(displayState.nodes); //TODO precompute when nodes change
    const thisNode = nodesById[nodeId];
    if (!thisNode) {
      return flowPosition;
    }
    console.log(flowPosition, nodeId, thisNode.position);
    if (thisNode.parentId === null || thisNode.parentId === undefined) {
      return subPositions(flowPosition, thisNode.position);
    }
    return flowToLocalPosition(subPositions(flowPosition, thisNode.position), thisNode.parentId);
  };
  //localPosition in coordinates of node with id nodeId to global (flow) coordinates
  const localToFlowPosition = (localPosition, nodeId) => {
    const nodesById = getNodesById(displayState.nodes); //TODO precompute when nodes change
    const thisNode = nodesById[nodeId];
    if (!thisNode) {
      return localPosition;
    }
    if (thisNode.parentId === null || thisNode.parentId === undefined) {
      return addPositions(localPosition, thisNode.position);
    }
    return localToFlowPosition(addPositions(localPosition, thisNode.position), thisNode.parentId);
  };
  const makeNode = (id, clientX, clientY) => {
    let parentId = getParentNodeId(clientX, clientY);
    // project the screen coordinates to pane coordinates
    let position = screenToFlowPosition({
      x: clientX,
      y: clientY,
    });
    if (parentId) {
      //adjust position to be relative to parent
      position = flowToLocalPosition(position, parentId);
    }
    const estimateLabelWidth = (label) => 50 + 7 * (label.length - 5);
    const label = `Task ${id}`;
    const size = { width: estimateLabelWidth(label), height: 36 };
    position = subPositions(position, { x: size.width / 2, y: size.height / 2 }); //start with middle of node at cursor
    //make node as child of parent
    const newNode: NodeData = {
      id,
      children: [],
      label,
      completed: false,
      lastManualResize: null,
      size,
      backgroundColor: "#111",
      position,
    };
    graph.addNode(newNode, parentId);
    const resizedNodesById = {};
    resizedNodesById[id] = { ...position, ...size };
    if (parentId) {
      resizeNodeToEncapsulateChildren(
        parentId,
        { ...getNodesById(nodes), [id]: { ...nodeDataToNode(newNode), parentId: parentId } },
        resizedNodesById,
      );
    }
    return newNode;
  };

  const makeEdge = (sourceId, targetId) => ({
    source: sourceId,
    target: targetId,
    id: `${sourceId}->${targetId}`,
  });
  const isValidConnection = (_) => false; //if we say true, it will create an edge outside of handleConnectEnd
  //stop dragging edge
  const handleConnectEnd: OnConnectEnd = async (event, connectionState) => {
    console.log("handleConnectEnd");
    const draggingFromSource = connectionState.fromHandle?.type === "source";

    const sourceNodeId = connectionState.fromNode?.id ?? "1";
    const targetNodeId = connectionState.toNode?.id;
    const { clientX, clientY } = "changedTouches" in event ? event.changedTouches[0] : event;

    const id = getId();
    let startId = sourceNodeId;
    let endId = targetNodeId;
    let createdNewNode = false;
    if (isNil(targetNodeId)) {
      makeNode(id, clientX, clientY);
      endId = id;
      createdNewNode = true;
    }
    if (!draggingFromSource) {
      //swap
      const temp = startId;
      startId = endId;
      endId = temp;
    }
    const newEdge = makeEdge(startId, endId);
    graph.addEdge(newEdge);
    displayState.edges = [...displayState.edges, addDefaultsToEdge(newEdge)];
    await refresh();
    if (createdNewNode) focusNewNode(id);
  };

  //stop dragging node
  const handleNodeDragStop: NodeTargetEventWithPointer<MouseEvent | TouchEvent, Node> = (
    event,
    defaultParentId: string | null = focusedNodeId,
  ) => {
    if (event.targetNode === null) {
      console.log("handleNodeDragStop called with null node. event:", event);
      return;
    }
    const { clientX, clientY } = event?.event;
    const thisNode = event.targetNode;
    const parentId = getParentNodeId(clientX, clientY, thisNode.id);
    const oldParentId = thisNode.parentId ?? defaultParentId;
    const newParentId = parentId ?? defaultParentId;
    if (parentId === thisNode.id) {
      return;
    }
    //due to some frontend sloppiness, the node we ended with the cursor on can be a child of the dragged node
    //you can trigger this most easily by dragging a parent node, grabbing a position right next to the border of its child
    //we don't want to create a cycle in the parent-child hierarchy
    //so check that parent is not a child or deep child of thisNode before continuing
    if (graph.isAncestor(thisNode.id, parentId)) {
      return;
    }
    //reparent on backend
    let newPos = localToFlowPosition(thisNode.position, thisNode.parentId);
    if (parentId) {
      newPos = flowToLocalPosition(newPos, parentId);
    }
    const newParentIdForDisplay = newParentId === focusedNodeId ? null : newParentId;
    updateNode(thisNode.id, { position: newPos, parentId: newParentIdForDisplay });
    graph.reparent(oldParentId, newParentId, thisNode.id);
    graph.refreshParentIds();
    graph.updateNode(thisNode.id, { position: newPos });
    const nodesById = getNodesById(nodes);
    if (!isNil(oldParentId)) {
      resizeNodeToEncapsulateChildren(oldParentId, nodesById);
    }
    if (!isNil(newParentId) && newParentId !== oldParentId) {
      resizeNodeToEncapsulateChildren(newParentId, nodesById);
    }
    refresh();
  };
  const focusNewNode = (id: string) => {
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        const labelEl = getNodeLabelElement(id);
        const editableEl = labelEl?.querySelector("[contenteditable]") as HTMLElement | null;
        if (!editableEl) return;
        editableEl.focus();
        const sel = window.getSelection();
        const range = document.createRange();
        range.selectNodeContents(editableEl);
        sel?.removeAllRanges();
        sel?.addRange(range);
      });
    });
  };

  //right click on background
  const handlePaneContextMenu = async ({ event }) => {
    console.log("handlePaneContextMenu");
    // Prevent native context menu from showing
    event.preventDefault();

    const { clientX, clientY } = event;
    const id = getId();
    makeNode(id, clientX, clientY);
    await refresh();
    focusNewNode(id);
  };
  //right click inside node
  const handleNodeContextMenu = async ({ event }) => {
    console.log("handleNodeContextMenu");
    // Prevent native context menu from showing
    event.preventDefault();

    const { clientX, clientY } = event;
    //make child node inside this node
    const id = getId();
    makeNode(id, clientX, clientY);
    await refresh();
    focusNewNode(id);
  };

  const clearGraph = () => {
    setGraph(new Graph([], []));
    globals.graph = graph;
    setFocusedNode(null);
    refresh();
  };

  const clearCompleted = () => {
    globals.graph.clearCompletedUnderNode(focusedNodeId);
    refresh();
  };

  const handleDelete = async ({ nodes: deletedNodes, edges: deletedEdges }) => {
    for (const node of deletedNodes) {
      graph.deleteNode(node.id);
      resizeNodeToEncapsulateChildren(node.parentId, {});
    }
    for (const edge of deletedEdges) {
      graph.deleteEdge(edge.id);
    }
    refresh();
    return true;
  };
  const getNodeLabelSize = (nodeId: string) => {
    const el = getNodeLabelElement(nodeId);
    if (!el) return undefined;
    const rect = el.getBoundingClientRect();
    const zoom = getZoom();
    return {
      width: Math.round(rect.width / zoom),
      height: Math.round(rect.height / zoom),
    };
  };

  //want that
  // - children stay where they are globally
  // - size of parent node changes to encapsulate children and parent contents with some padding on all sides
  // - center of parent node moves to center of (children and parent contents)
  //resizedNodesById caches nodes which have been resized by this resize operation and their new sizes
  //this is because that info doesn't propagate immediately in svelteflow
  const resizeNodeToEncapsulateChildren = (nodeId, nodesById, resizedNodesById = {}) => {
    console.log("resizing", nodeId, { ...resizedNodesById });
    if (Object.keys(nodesById).length === 0) {
      nodesById = getNodesById(nodes);
    }
    if (!(nodeId in nodesById)) {
      return;
    }
    if (nodeId === focusedNodeId) {
      return;
    }
    //gather data needed
    //1. current size of parent's label
    const labelSize = getNodeLabelSize(nodeId);
    //2. current offset of parent
    const thisNode = nodesById[nodeId];
    //3. list of child nodes
    const children = [];
    for (const otherId in nodesById) {
      const node = nodesById[otherId];
      if (node?.parentId === nodeId) {
        children.push(node);
      }
    }
    //rects of child nodes in flow coordinates
    const childRectsFlowCoordinates = children
      .map((n) => getNodeRectLocalCoordinates(n, resizedNodesById))
      .map((r) => ({ ...r, ...localToFlowPosition(r, nodeId) }));
    //determine new size of this node
    //bounding rectangle of children (flow coordinates)
    const childBounds = getBoundingRect(childRectsFlowCoordinates);
    //4. padding — scale with content width to avoid circular dependency on node size
    const contentRefWidth = childBounds.width > 0 ? childBounds.width : labelSize.width || 200;
    const padding = Math.max(MIN_PADDING, contentRefWidth * PADDING_SCALE);

    //labelSize will be different after resizing to fit children - estimate new size of label
    //font-size is proportional to node width, so wider nodes have larger text
    //height = oldHeight * (newFont/oldFont)^2 * (oldWidth/newWidth)
    const widthRatio = labelSize.width / childBounds.width;
    const vertPad = 10;
    const currentFontSize = Math.max(MIN_FONT_SIZE, (labelSize.width + 2 * padding) * FONT_SCALE);
    const newNodeWidth = childBounds.width + 2 * padding;
    const newFontSize = Math.max(MIN_FONT_SIZE, newNodeWidth * FONT_SCALE);
    const heightOfOneLine = newFontSize * 1.5;
    let resultLabelHeight = heightOfOneLine;
    if (childBounds.width > 0) {
      const fontSizeRatio = newFontSize / currentFontSize;
      resultLabelHeight = Math.max(heightOfOneLine, labelSize.height * fontSizeRatio * widthRatio);
    }
    const newLabelSize = {
      width: childBounds.width,
      height: resultLabelHeight,
    };

    //determine new xy and size of parent minus padding (flow coordinates)
    let contentBounds = {
      x: childBounds.x,
      y: childBounds.y - newLabelSize.height - vertPad,
      width: childBounds.width,
      height: childBounds.height + newLabelSize.height + vertPad,
    };
    if (children.length === 0) {
      const flowPos = localToFlowPosition(thisNode.position, thisNode?.parentId);
      contentBounds = {
        x: flowPos.x + thisNode.measured.width / 2,
        y: flowPos.y + thisNode.measured.height / 2,
        width: newLabelSize.width,
        height: newLabelSize.height + vertPad,
      };
    }

    const svelteflowBounds = getNodesBounds(children); //this returns bounding rect as top left corner in global coords + width/height
    console.log("bounds (reported from svelteflow)", svelteflowBounds);
    console.log("childBounds (estimated, should match svelteflow)", childBounds);
    console.log("total contentBounds (children + node label)", contentBounds);
    const newSize = { width: contentBounds.width + 2 * padding, height: contentBounds.height + 2 * padding };
    console.log("new size", newSize);
    console.log("labelSize", labelSize);
    console.log("newLabelSize", newLabelSize);
    const backendNode = graph.getNode(nodeId);
    {
      //don't resize smaller than manual resize
      if (backendNode) {
        const lastManualResize = backendNode.lastManualResize;
        if (lastManualResize) {
          newSize.width = Math.max(newSize.width, lastManualResize.width);
          newSize.height = Math.max(newSize.height, lastManualResize.height);
        }
      }
    }
    //figure out diff in position for parent
    const newParentPos = subPositions({ x: contentBounds.x, y: contentBounds.y }, { x: padding, y: padding });
    //need to set this node's position in coords relative to its parent
    const newParentPosLocal = flowToLocalPosition(newParentPos, thisNode?.parentId);
    console.log(
      "parent's position has changed from",
      thisNode.position,
      "to",
      newParentPosLocal,
      "(",
      newParentPos,
      ")",
    );
    const parentPosDiff = subPositions(newParentPosLocal, thisNode.position);
    console.log("parent has moved by ", parentPosDiff);
    //figure out diff in local position for children
    updateNode(thisNode.id, { ...newSize, position: newParentPosLocal });
    graph.updateNode(thisNode.id, { size: newSize, position: newParentPosLocal });
    resizedNodesById[thisNode.id] = { ...newParentPosLocal, ...newSize };
    //reposition children for new offset
    for (const node of children) {
      let positionToKeep = node.position;
      if (node.id in resizedNodesById) {
        positionToKeep = { ...resizedNodesById[node.id] };
      }
      const newPos = subPositions(positionToKeep, parentPosDiff);
      updateNode(node.id, { position: newPos });
      graph.updateNode(node.id, { position: newPos });
    }

    //resize parent recursively
    if (!isNil(backendNode.parentId)) {
      resizeNodeToEncapsulateChildren(backendNode.parentId, nodesById, resizedNodesById);
    }
  };
  const duplicateNode = async (nodeId: string) => {
    const node = graph.getNode(nodeId);
    if (!node) return;
    const parentId = graph.getParent(nodeId)?.id ?? null;
    graph.addGraphAtNode(new Graph([node], graph.edges), parentId);
    nextNodeId = getHighestNumericId(graph.nodes) + 1;
    await refresh();
  };
  const setFocusedNode = async (nodeId: string | null) => {
    const prevFocusedNode = focusedNodeId;
    focusedNodeId = nodeId;
    if (focusedNodeId === null) {
      localStorage.removeItem(FOCUSED_NODE_ID_KEY);
    } else {
      localStorage.setItem(FOCUSED_NODE_ID_KEY, focusedNodeId);
    }
    refresh(false).then(() => {
      fitView();
    });
    await new Promise<void>((r) => requestAnimationFrame(() => requestAnimationFrame(() => r())));
    resizeNodeToEncapsulateChildren(prevFocusedNode, {});
  };
  const moveUp = () => {
    if (focusedNodeId === null) return;
    const parentId = graph.getParent(focusedNodeId)?.id ?? null;
    setFocusedNode(parentId);
  };
  let titleEditable: HTMLElement;
  // Whenever the user types, resize the box
  const handleTitleBlur = () => {
    title = titleEditable.innerText;
    if (focusedNodeId === null) {
      graph.setTitle(titleEditable.innerText);
    } else {
      globals.graph.updateNode(focusedNodeId, { label: title });
    }
    saveGraphToLocalStorage(graph);
    refresh(false);
  };
  const handleTitleKeydown = (e: KeyboardEvent) => {
    e.stopPropagation();
    if (e.key === "Enter") {
      e.preventDefault();
      titleEditable.blur();
    }
  };
  const getHiddenStyle = (visible: boolean) => (visible ? "" : "visibility:hidden;pointer-events:none;");

  const handleNodePointerEnter = ({ node }) => {
    hoveredNodeId = node.id;
    // updateNode(node.id, { class: "force-hovered", zIndex: 9999 });
  };
  const handleNodePointerLeave = ({ node }) => {
    hoveredNodeId = null;
    updateNode(node.id, { class: "" });
  };

  globals.refresh = refresh;
  globals.graph = graph;
  globals.setFocusedNode = setFocusedNode;
  globals.resizeNodeToEncapsulateChildren = resizeNodeToEncapsulateChildren;
  globals.duplicateNode = duplicateNode;
  globals.editNodeMetadata = (id: string) => (editingNodeId = id);
  //in case link gets broken
  $effect(() => {
    globals.refresh = refresh;
    globals.graph = graph;
    globals.setFocusedNode = setFocusedNode;
    globals.resizeNodeToEncapsulateChildren = resizeNodeToEncapsulateChildren;
    globals.duplicateNode = duplicateNode;
    globals.editNodeMetadata = (id: string) => (editingNodeId = id);
  });
</script>

<!-- Hidden file input for “Load” -->
<input
  type="file"
  accept="application/json,.json,.zst"
  bind:this={fileInput}
  onchange={loadGraphFromFile}
  style="display: none;"
/>

<SvelteFlow
  bind:nodes
  bind:edges
  {colorMode}
  {nodeTypes}
  defaultEdgeOptions={edgeDefaults}
  fitView
  onconnectend={handleConnectEnd}
  onnodedragstop={handleNodeDragStop}
  onpanecontextmenu={handlePaneContextMenu}
  onnodecontextmenu={handleNodeContextMenu}
  onnodepointerenter={handleNodePointerEnter}
  onnodepointerleave={handleNodePointerLeave}
  ondelete={handleDelete}
  {isValidConnection}
  minZoom={0.05}
  maxZoom={6}
>
  <Panel position="top-center" class="titlebar" aria-hidden="true">
    <div class="titlebar-container">
      <h1
        class="title"
        bind:this={titleEditable}
        contenteditable="true"
        spellcheck="false"
        onblur={handleTitleBlur}
        onkeydowncapture={handleTitleKeydown}
      >
        {title}
      </h1>
      <div class="titlebar-controls">
        {#if focusedNodeId !== null}
          <button class="move-up-btn" title="move up" onclick={moveUp}>⬆</button>
          <button class="move-up-btn" title="top level" onclick={() => setFocusedNode(null)}>⬆⬆</button>
        {/if}
        <!-- TODO put back once we know how to refer to theme colors -->
        <!-- <select bind:value={colorMode}>
          <option value="dark">dark mode</option>
          <option value="light">light mode</option>
          <option value="system">system</option>
        </select> -->
        <!--TODO filter by set of assignees-->
        <!--TODO node search bar-->
      </div>
    </div>
  </Panel>
  <Background />
  <Controls />
  <MiniMap />
  <Panel class="sidebar-panel" style="display:flex; flex-direction: column; gap:3px; ">
    <div style="display:flex; flex-direction:row; gap:4px; align-items:center;">
      <button onclick={() => saveObjToFile(graph.getSerialized(), slugify(graph.title) + ".json")}> 💾 Save </button>
      <label style="display:flex; align-items:center; gap:2px; font-size:11px; color:#aaa; cursor:pointer;">
        <input type="checkbox" bind:checked={compressOnSave} />
        compress
      </label>
    </div>
    <div style="display:flex; flex-direction: row; gap:2px; align-items:center;">
      <button onclick={triggerLoad}> 📂 Load </button>
      <select bind:value={importMode}>
        <option value="replace">replace</option>
        <option value="merge">merge at root</option>
        <option value="as-node">as node</option>
      </select>
    </div>
    <button onclick={clearGraph}> Clear </button>
    <button onclick={clearCompleted}> Clear Completed </button>
    <div style="display:flex; flex-direction: row; gap:3px;">
      <button
        style={getHiddenStyle(undoRedoState.canUndo)}
        onclick={() => {
          setGraph(undo());
          refresh(false);
        }}
      >
        ↩
      </button>
      <button
        style={getHiddenStyle(undoRedoState.canRedo)}
        onclick={() => {
          setGraph(redo());
          refresh(false);
        }}
      >
        ↪
      </button>
    </div>
    <!-- TODO put back once we know how to refer to theme colors -->
    <!-- <select bind:value={colorMode}>
      <option value="dark">dark mode</option>
      <option value="light">light mode</option>
      <option value="system">system</option>
    </select> -->
    <!--TODO filter by set of assignees-->
    <!--TODO node search bar-->
  </Panel>
</SvelteFlow>

{#if editingNodeId}
  <NodeEditModal nodeId={editingNodeId} onClose={() => (editingNodeId = null)} />
{/if}

<style>
  .flow-root {
    width: 100%;
    height: 100vh; /* or your own container size */
  }

  /* Make the whole panel non-interactive so you can drag/pan beneath it */
  .titlebar {
    pointer-events: none;
    padding-top: 0.5rem;
  }

  .titlebar-container {
    pointer-events: auto;
    backdrop-filter: blur(4px);
    border-radius: 8px;
    padding: 0.25rem 0.5rem 0.4rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
  }

  .titlebar-controls {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 6px;
  }

  .title {
    pointer-events: auto;
    margin: 0;
    line-height: 1;
    padding: 0.25rem 0.75rem;
    font-weight: 800;
    font-size: clamp(20px, 4vw, 80px);
    letter-spacing: 0.02em;
    color: rgba(255, 255, 255, 0.95);
    text-shadow: 0 2px 12px rgba(0, 0, 0, 0.35);
  }

  @media print {
    .titlebar {
      display: none;
    }
  }
</style>
