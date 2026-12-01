[Mobile Air Canvas Web App.html](https://github.com/user-attachments/files/35679201/Mobile.Air.Canvas.Web.App.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Air Canvas Mobile</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <style>
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      touch-action: none;
      -webkit-touch-callout: none;
      user-select: none;
      overflow: hidden;
      background-color: #0b0f19;
    }
    
    /* Mirror the camera container for natural user interaction */
    .mirrored {
      transform: scaleX(-1);
    }

    /* Glassmorphism utility */
    .glass-panel {
      background: rgba(15, 23, 42, 0.78);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.12);
      box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.45);
    }

    .glass-btn {
      background: rgba(30, 41, 59, 0.7);
      border: 1px solid rgba(255, 255, 255, 0.15);
      backdrop-filter: blur(8px);
      transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .glass-btn:active, .glass-btn.active {
      background: rgba(59, 130, 246, 0.85);
      border-color: rgba(147, 197, 253, 0.8);
      box-shadow: 0 0 15px rgba(59, 130, 246, 0.5);
      transform: scale(0.96);
    }

    .glass-btn.eraser-active {
      background: rgba(239, 68, 68, 0.85);
      border-color: rgba(252, 165, 165, 0.8);
      box-shadow: 0 0 15px rgba(239, 68, 68, 0.5);
    }

    /* Subtle cursor glow for virtual fingertip */
    .cursor-glow {
      position: absolute;
      pointer-events: none;
      border-radius: 50%;
      transform: translate(-50%, -50%);
      transition: width 0.1s, height 0.1s, opacity 0.2s;
      z-index: 40;
    }

    /* Scrollbar hide for toolbar overflow */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="relative w-screen h-screen m-0 p-0 text-white select-none">

  <!-- Container holding camera feed and canvases (Mirrored horizontally) -->
  <div id="viewport-container" class="relative w-full h-full mirrored overflow-hidden bg-black">
    <!-- Raw webcam stream -->
    <video id="webcam" class="absolute inset-0 w-full h-full object-cover" autoplay playsinline muted></video>
    
    <!-- Persistent canvas where strokes and finalized shapes reside -->
    <canvas id="paint-canvas" class="absolute inset-0 w-full h-full object-cover pointer-events-none"></canvas>
    
    <!-- Ephemeral canvas for hand skeleton rendering and real-time shape previews -->
    <canvas id="preview-canvas" class="absolute inset-0 w-full h-full object-cover pointer-events-none"></canvas>
  </div>

  <!-- Virtual on-screen cursor pointer (Non-mirrored coordinates) -->
  <div id="virtual-cursor" class="cursor-glow hidden border-2 border-white/90"></div>

  <header class="absolute top-0 left-0 right-0 z-30 p-2 sm:p-3 pointer-events-auto flex flex-col gap-2">
    <!-- Top info status bar -->
    <div class="flex items-center justify-between max-w-4xl mx-auto w-full px-2">
      <div class="flex items-center space-x-2">
        <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-blue-600/80 shadow-md font-bold text-xs tracking-wider">
          <i class="fa-solid fa-wand-magic-sparkles text-sm"></i>
        </span>
        <h1 class="text-sm sm:text-base font-bold tracking-wide bg-gradient-to-r from-blue-400 via-indigo-300 to-teal-300 bg-clip-text text-transparent">
          AirCanvas<span class="text-xs px-1.5 py-0.5 ml-1.5 rounded-full bg-blue-500/20 text-blue-300 border border-blue-500/30">PRO</span>
        </h1>
      </div>

      <!-- Mode and Tracking Status Pill -->
      <div class="flex items-center space-x-2">
        <div id="status-badge" class="glass-panel px-3 py-1 rounded-full text-xs font-semibold flex items-center space-x-1.5 text-amber-300 border-amber-500/30">
          <span class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
          <span id="status-text">Standby</span>
        </div>
        <div id="fps-counter" class="glass-panel px-2.5 py-1 rounded-full text-[11px] font-mono text-gray-300">
          -- FPS
        </div>
      </div>
    </div>

    <!-- Main Tool & Color Palette Strip -->
    <div class="glass-panel rounded-2xl p-2 max-w-4xl mx-auto w-full flex flex-col md:flex-row items-center gap-2">
      
      <!-- Color Palette -->
      <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar w-full md:w-auto pb-1 md:pb-0" id="color-palette-bar">
        <span class="text-[10px] uppercase font-bold text-gray-400 tracking-wider pl-1 pr-1 hidden sm:inline">Color</span>
        
        <!-- Palette circles -->
        <button data-color="#2563eb" class="color-btn w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-blue-600 border-2 border-white shadow-lg active scale-110 flex-shrink-0" title="Blue"></button>
        <button data-color="#16a34a" class="color-btn w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-green-600 border-2 border-transparent hover:border-white/60 shadow-lg flex-shrink-0" title="Green"></button>
        <button data-color="#dc2626" class="color-btn w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-red-600 border-2 border-transparent hover:border-white/60 shadow-lg flex-shrink-0" title="Red"></button>
        <button data-color="#facc15" class="color-btn w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-yellow-400 border-2 border-transparent hover:border-white/60 shadow-lg flex-shrink-0" title="Yellow"></button>
        <button data-color="#ea580c" class="color-btn w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-orange-600 border-2 border-transparent hover:border-white/60 shadow-lg flex-shrink-0" title="Orange"></button>
        <button data-color="#ffffff" class="color-btn w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-white border-2 border-transparent hover:border-white/60 shadow-lg flex-shrink-0" title="White"></button>
      </div>

      <div class="h-px md:h-6 w-full md:w-px bg-white/10 mx-1"></div>

      <!-- Action & Drawing Tools -->
      <div class="flex items-center justify-between md:justify-start gap-1 sm:gap-1.5 w-full md:w-auto overflow-x-auto no-scrollbar">
        <div class="flex items-center gap-1">
          <button id="tool-free" data-tool="free" class="tool-btn glass-btn active text-xs font-medium px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl flex items-center space-x-1.5">
            <i class="fa-solid fa-paintbrush text-xs"></i>
            <span>Draw</span>
          </button>
          
          <button id="tool-rect" data-tool="rect" class="tool-btn glass-btn text-xs font-medium px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl flex items-center space-x-1.5">
            <i class="fa-regular fa-square text-xs"></i>
            <span>Box</span>
          </button>
          
          <button id="tool-circ" data-tool="circ" class="tool-btn glass-btn text-xs font-medium px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl flex items-center space-x-1.5">
            <i class="fa-regular fa-circle text-xs"></i>
            <span>Circle</span>
          </button>

          <button id="tool-eraser" data-tool="eraser" class="tool-btn glass-btn text-xs font-medium px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl flex items-center space-x-1.5 text-rose-300">
            <i class="fa-solid fa-eraser text-xs"></i>
            <span>Eraser</span>
          </button>
        </div>

        <div class="flex items-center gap-1 ml-auto md:ml-2">
          <!-- Undo Button -->
          <button id="btn-undo" class="glass-btn text-xs font-medium px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl flex items-center space-x-1 hover:text-blue-300" title="Undo">
            <i class="fa-solid fa-rotate-left"></i>
          </button>

          <!-- Clear Canvas Button -->
          <button id="btn-clear" class="glass-btn text-xs font-medium px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl flex items-center space-x-1 text-red-400 hover:bg-red-500/20" title="Clear all">
            <i class="fa-solid fa-trash-can"></i>
          </button>

          <!-- Download Snapshot -->
          <button id="btn-save" class="glass-btn text-xs font-medium px-2.5 py-1.5 sm:px-3 sm:py-2 rounded-xl flex items-center space-x-1 text-emerald-400 hover:bg-emerald-500/20" title="Save snapshot">
            <i class="fa-solid fa-download"></i>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Bottom Gesture Quick Guide Card -->
  <div class="absolute bottom-3 left-1/2 -translate-x-1/2 z-20 pointer-events-none w-[92%] max-w-md">
    <div class="glass-panel rounded-2xl py-2 px-3 text-center flex items-center justify-around text-xs text-gray-300">
      <div class="flex items-center space-x-1.5">
        <span class="w-6 h-6 rounded-full bg-blue-500/20 text-blue-400 inline-flex items-center justify-center font-bold text-[11px] border border-blue-500/30">👆</span>
        <span class="text-[11px] font-medium"><b class="text-white">1 Finger:</b> Draw</span>
      </div>
      <div class="w-px h-4 bg-white/20"></div>
      <div class="flex items-center space-x-1.5">
        <span class="w-6 h-6 rounded-full bg-purple-500/20 text-purple-400 inline-flex items-center justify-center font-bold text-[11px] border border-purple-500/30">✌️</span>
        <span class="text-[11px] font-medium"><b class="text-white">2 Fingers:</b> Select / Hover</span>
      </div>
      <div class="w-px h-4 bg-white/20"></div>
      <div class="flex items-center space-x-1.5">
        <span class="w-6 h-6 rounded-full bg-emerald-500/20 text-emerald-400 inline-flex items-center justify-center font-bold text-[11px] border border-emerald-500/30">🖐️</span>
        <span class="text-[11px] font-medium"><b class="text-white">Open Hand:</b> Commit Shape</span>
      </div>
    </div>
  </div>

  <!-- Camera Permission & Initialization Modal -->
  <div id="start-modal" class="fixed inset-0 z-50 flex items-center justify-center bg-slate-950/90 backdrop-blur-md p-4">
    <div class="glass-panel max-w-sm w-full rounded-3xl p-6 text-center space-y-4 shadow-2xl border border-white/20">
      <div class="w-16 h-16 rounded-2xl bg-gradient-to-tr from-blue-600 to-indigo-500 mx-auto flex items-center justify-center text-2xl text-white shadow-lg shadow-blue-500/30">
        <i class="fa-solid fa-camera-rotate"></i>
      </div>
      <div>
        <h2 class="text-xl font-bold text-white tracking-wide">Start Mobile Air Canvas</h2>
        <p class="text-xs text-gray-300 mt-1 leading-relaxed">
          Draw in the air using front-camera gestures powered by Google MediaPipe AI.
        </p>
      </div>

      <div class="text-left text-xs text-gray-300 bg-slate-900/60 p-3 rounded-xl border border-white/5 space-y-1.5">
        <p><b class="text-blue-400">1.</b> Allow front-facing camera permission.</p>
        <p><b class="text-blue-400">2.</b> Prop up your phone 1.5 - 3 ft away.</p>
        <p><b class="text-blue-400">3.</b> Index finger draws; two fingers navigate toolbar.</p>
      </div>

      <button id="btn-start-camera" class="w-full py-3.5 px-4 rounded-xl bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-500 hover:to-indigo-500 text-white font-semibold text-sm shadow-xl shadow-blue-600/30 transition active:scale-95 flex items-center justify-center space-x-2">
        <i class="fa-solid fa-play"></i>
        <span>Enable Camera & Begin</span>
      </button>

      <p id="loading-msg" class="text-xs text-amber-300 font-medium hidden">
        <i class="fa-solid fa-circle-notch fa-spin mr-1"></i> Loading MediaPipe AI model...
      </p>
    </div>
  </div>

  <!-- Toast Alert Notification Box -->
  <div id="toast" class="fixed top-24 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-300 opacity-0 transform -translate-y-2 glass-panel px-4 py-2 rounded-xl text-xs font-semibold text-white flex items-center space-x-2">
    <i id="toast-icon" class="fa-solid fa-check text-emerald-400"></i>
    <span id="toast-text">Action completed</span>
  </div>

  <script type="module">
    import {
      HandLandmarker,
      FilesetResolver
    } from "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14";

    // Application state
    const state = {
      currentColor: "#2563eb",
      currentTool: "free", // "free", "rect", "circ", "eraser"
      brushSize: 6,
      eraserSize: 32,
      isDrawing: false,
      handDetected: false,
      currentMode: "Standby", // "Standby", "Drawing", "Selection", "Shape"
      lastPoint: null,
      shapeStartPoint: null,
      history: [],
      maxHistory: 15
    };

    // DOM Elements
    const video = document.getElementById("webcam");
    const paintCanvas = document.getElementById("paint-canvas");
    const previewCanvas = document.getElementById("preview-canvas");
    const paintCtx = paintCanvas.getContext("2d");
    const previewCtx = previewCanvas.getContext("2d");
    const virtualCursor = document.getElementById("virtual-cursor");
    const statusBadge = document.getElementById("status-badge");
    const statusText = document.getElementById("status-text");
    const fpsCounter = document.getElementById("fps-counter");
    const startModal = document.getElementById("start-modal");
    const btnStartCamera = document.getElementById("btn-start-camera");
    const loadingMsg = document.getElementById("loading-msg");

    let handLandmarker = null;
    let runningMode = "VIDEO";
    let lastVideoTime = -1;
    let frameCounter = 0;
    let lastFpsUpdate = performance.now();
    let animFrameId = null;

    function showToast(message, icon = "fa-check", color = "text-emerald-400") {
      const toast = document.getElementById("toast");
      const toastText = document.getElementById("toast-text");
      const toastIcon = document.getElementById("toast-icon");

      toastText.innerText = message;
      toastIcon.className = `fa-solid ${icon} ${color}`;

      toast.classList.remove("opacity-0", "-translate-y-2");
      toast.classList.add("opacity-100", "translate-y-0");

      setTimeout(() => {
        toast.classList.remove("opacity-100", "translate-y-0");
        toast.classList.add("opacity-0", "-translate-y-2");
      }, 2200);
    }

    function resizeCanvases() {
      const width = window.innerWidth;
      const height = window.innerHeight;

      // Preserve current drawn image data during orientation or window resize
      let tempCanvas = null;
      if (paintCanvas.width > 0 && paintCanvas.height > 0) {
        tempCanvas = document.createElement("canvas");
        tempCanvas.width = paintCanvas.width;
        tempCanvas.height = paintCanvas.height;
        tempCanvas.getContext("2d").drawImage(paintCanvas, 0, 0);
      }

      paintCanvas.width = width;
      paintCanvas.height = height;
      previewCanvas.width = width;
      previewCanvas.height = height;

      if (tempCanvas) {
        paintCtx.drawImage(tempCanvas, 0, 0, width, height);
      }
    }

    window.addEventListener("resize", resizeCanvases);
    resizeCanvases();

    async function initHandLandmarker() {
      try {
        const vision = await FilesetResolver.forVisionTasks(
          "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm"
        );
        handLandmarker = await HandLandmarker.createFromOptions(vision, {
          baseOptions: {
            modelAssetPath: "https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task",
            delegate: "GPU"
          },
          runningMode: runningMode,
          numHands: 1,
          minHandDetectionConfidence: 0.7,
          minHandPresenceConfidence: 0.7,
          minTrackingConfidence: 0.7
        });
        return true;
      } catch (err) {
        console.error("Failed to load MediaPipe model:", err);
        showToast("Error initializing AI models", "fa-triangle-exclamation", "text-rose-400");
        return false;
      }
    }

    async function startCamera() {
      btnStartCamera.disabled = true;
      loadingMsg.classList.remove("hidden");

      const modelReady = await initHandLandmarker();
      if (!modelReady) {
        btnStartCamera.disabled = false;
        loadingMsg.classList.add("hidden");
        return;
      }

      try {
        const stream = await navigator.mediaDevices.getUserMedia({
          video: {
            facingMode: "user",
            width: { ideal: 1280 },
            height: { ideal: 720 }
          },
          audio: false
        });

        video.srcObject = stream;
        video.addEventListener("loadeddata", () => {
          startModal.classList.add("hidden");
          saveHistoryState();
          requestAnimationFrame(processLoop);
          showToast("Camera active - Ready to draw!", "fa-camera", "text-blue-400");
        });
      } catch (err) {
        console.error("Camera access failed:", err);
        loadingMsg.classList.add("hidden");
        btnStartCamera.disabled = false;
        showToast("Camera permission denied", "fa-circle-xmark", "text-rose-400");
      }
    }

    btnStartCamera.addEventListener("click", startCamera);

    function saveHistoryState() {
      if (state.history.length >= state.maxHistory) {
        state.history.shift();
      }
      state.history.push(paintCtx.getImageData(0, 0, paintCanvas.width, paintCanvas.height));
    }

    function undoLast() {
      if (state.history.length > 1) {
        state.history.pop(); // Remove current state
        const prevState = state.history[state.history.length - 1];
        paintCtx.putImageData(prevState, 0, 0);
        showToast("Undo performed", "fa-rotate-left", "text-blue-400");
      } else if (state.history.length === 1) {
        paintCtx.clearRect(0, 0, paintCanvas.width, paintCanvas.height);
        showToast("Canvas restored to clean", "fa-trash", "text-gray-400");
      }
    }

    function setupToolbarEvents() {
      // Color choices
      const colorBtns = document.querySelectorAll(".color-btn");
      colorBtns.forEach(btn => {
        btn.addEventListener("click", () => {
          colorBtns.forEach(b => {
            b.classList.remove("active", "scale-110", "border-white");
            b.classList.add("border-transparent");
          });
          btn.classList.add("active", "scale-110", "border-white");
          btn.classList.remove("border-transparent");
          state.currentColor = btn.getAttribute("data-color");
          
          if (state.currentTool === "eraser") {
            setTool("free");
          }
          showToast(`Color selected`, "fa-palette", "text-blue-400");
        });
      });

      // Tool switches
      const toolBtns = document.querySelectorAll(".tool-btn");
      function setTool(toolName) {
        state.currentTool = toolName;
        toolBtns.forEach(btn => {
          btn.classList.remove("active", "eraser-active");
          if (btn.getAttribute("data-tool") === toolName) {
            btn.classList.add(toolName === "eraser" ? "eraser-active" : "active");
          }
        });
      }

      toolBtns.forEach(btn => {
        btn.addEventListener("click", () => {
          const tool = btn.getAttribute("data-tool");
          setTool(tool);
          showToast(`Tool: ${tool.toUpperCase()}`, "fa-screwdriver-wrench", "text-teal-400");
        });
      });

      // Clear button
      document.getElementById("btn-clear").addEventListener("click", () => {
        paintCtx.clearRect(0, 0, paintCanvas.width, paintCanvas.height);
        saveHistoryState();
        showToast("Canvas Cleared", "fa-trash-can", "text-rose-400");
      });

      // Undo button
      document.getElementById("btn-undo").addEventListener("click", undoLast);

      // Save / Snapshot
      document.getElementById("btn-save").addEventListener("click", saveSnapshot);
    }

    setupToolbarEvents();

    function saveSnapshot() {
      // Create temporary composite canvas to flip image back properly
      const exportCanvas = document.createElement("canvas");
      exportCanvas.width = paintCanvas.width;
      exportCanvas.height = paintCanvas.height;
      const expCtx = exportCanvas.getContext("2d");

      // Draw dark background
      expCtx.fillStyle = "#0f172a";
      expCtx.fillRect(0, 0, exportCanvas.width, exportCanvas.height);

      // Draw drawing content (invert back the mirrored canvas)
      expCtx.save();
      expCtx.scale(-1, 1);
      expCtx.drawImage(paintCanvas, -exportCanvas.width, 0);
      expCtx.restore();

      const imageURL = exportCanvas.toDataURL("image/png");
      const downloadLink = document.createElement("a");
      downloadLink.href = imageURL;
      downloadLink.download = `AirCanvas-${new Date().toISOString().slice(0, 10)}.png`;
      document.body.appendChild(downloadLink);
      downloadLink.click();
      document.body.removeChild(downloadLink);
      showToast("Drawing saved to device", "fa-download", "text-emerald-400");
    }

    let lastHoverElement = null;
    let hoverStartTime = 0;

    function handleSelectionHover(unmirroredX, unmirroredY) {
      const target = document.elementFromPoint(unmirroredX, unmirroredY);
      if (!target) return;

      const clickable = target.closest("button, .color-btn, .tool-btn");
      if (clickable) {
        if (lastHoverElement === clickable) {
          if (performance.now() - hoverStartTime > 600) {
            clickable.click();
            hoverStartTime = performance.now() + 1000; // debounce repeat clicks
          }
        } else {
          lastHoverElement = clickable;
          hoverStartTime = performance.now();
        }
      } else {
        lastHoverElement = null;
      }
    }

    function drawStroke(x1, y1, x2, y2, color, size, isEraser = false) {
      paintCtx.save();
      paintCtx.beginPath();
      paintCtx.moveTo(x1, y1);
      paintCtx.lineTo(x2, y2);
      paintCtx.strokeStyle = color;
      paintCtx.lineWidth = size;
      paintCtx.lineCap = "round";
      paintCtx.lineJoin = "round";

      if (isEraser) {
        paintCtx.globalCompositeOperation = "destination-out";
      } else {
        paintCtx.globalCompositeOperation = "source-over";
      }

      paintCtx.stroke();
      paintCtx.restore();
    }

    function renderShape(targetCtx, tool, x1, y1, x2, y2, color, size, isEraser = false) {
      targetCtx.save();
      targetCtx.beginPath();
      targetCtx.strokeStyle = color;
      targetCtx.lineWidth = size;
      targetCtx.lineCap = "round";
      targetCtx.lineJoin = "round";

      if (isEraser) {
        targetCtx.globalCompositeOperation = "destination-out";
      } else {
        targetCtx.globalCompositeOperation = "source-over";
      }

      if (tool === "rect") {
        const width = x2 - x1;
        const height = y2 - y1;
        targetCtx.strokeRect(x1, y1, width, height);
      } else if (tool === "circ") {
        const radius = Math.hypot(x2 - x1, y2 - y1);
        targetCtx.arc(x1, y1, radius, 0, Math.PI * 2);
        targetCtx.stroke();
      }

      targetCtx.restore();
    }

    function updateCursor(x, y, mode) {
      if (!x || !y) {
        virtualCursor.classList.add("hidden");
        return;
      }

      virtualCursor.classList.remove("hidden");
      // Screen cursor is placed in viewport window coordinates (un-mirrored)
      virtualCursor.style.left = `${x}px`;
      virtualCursor.style.top = `${y}px`;

      if (mode === "Drawing") {
        virtualCursor.style.width = `${state.currentTool === "eraser" ? state.eraserSize : 18}px`;
        virtualCursor.style.height = `${state.currentTool === "eraser" ? state.eraserSize : 18}px`;
        virtualCursor.style.backgroundColor = state.currentTool === "eraser" ? "rgba(239, 68, 68, 0.4)" : state.currentColor;
        virtualCursor.style.borderColor = "#ffffff";
      } else if (mode === "Selection") {
        virtualCursor.style.width = "26px";
        virtualCursor.style.height = "26px";
        virtualCursor.style.backgroundColor = "rgba(168, 85, 247, 0.4)";
        virtualCursor.style.borderColor = "#c084fc";
      } else if (mode === "Shape") {
        virtualCursor.style.width = "18px";
        virtualCursor.style.height = "18px";
        virtualCursor.style.backgroundColor = "rgba(59, 130, 246, 0.7)";
        virtualCursor.style.borderColor = "#93c5fd";
      }
    }

    function updateStatusUI(mode, activeColor) {
      statusText.innerText = mode;
      statusBadge.className = `glass-panel px-3 py-1 rounded-full text-xs font-semibold flex items-center space-x-1.5 border`;
      
      const dot = statusBadge.querySelector("span:first-child");

      if (mode === "Drawing") {
        statusBadge.classList.add("text-blue-400", "border-blue-500/30");
        dot.className = "w-2 h-2 rounded-full bg-blue-400 animate-pulse";
      } else if (mode === "Selection") {
        statusBadge.classList.add("text-purple-400", "border-purple-500/30");
        dot.className = "w-2 h-2 rounded-full bg-purple-400 animate-pulse";
      } else if (mode === "Shape") {
        statusBadge.classList.add("text-emerald-400", "border-emerald-500/30");
        dot.className = "w-2 h-2 rounded-full bg-emerald-400 animate-ping";
      } else {
        statusBadge.classList.add("text-amber-300", "border-amber-500/30");
        dot.className = "w-2 h-2 rounded-full bg-amber-400";
      }
    }

    async function processLoop() {
      // Calculate dynamic FPS display
      frameCounter++;
      const now = performance.now();
      if (now - lastFpsUpdate >= 1000) {
        fpsCounter.innerText = `${frameCounter} FPS`;
        frameCounter = 0;
        lastFpsUpdate = now;
      }

      previewCtx.clearRect(0, 0, previewCanvas.width, previewCanvas.height);

      if (video.currentTime !== lastVideoTime && handLandmarker) {
        lastVideoTime = video.currentTime;
        const startTimeMs = performance.now();
        const results = handLandmarker.detectForVideo(video, startTimeMs);

        if (results.landmarks && results.landmarks.length > 0) {
          const landmarks = results.landmarks[0];
          const canvasWidth = paintCanvas.width;
          const canvasHeight = paintCanvas.height;

          // Landmark 8: Index Finger Tip, Landmark 6: Index PIP joint
          // Landmark 12: Middle Finger Tip, Landmark 10: Middle PIP joint
          // Landmark 16: Ring Tip, Landmark 20: Pinky Tip
          const indexTip = landmarks[8];
          const indexPip = landmarks[6];
          const middleTip = landmarks[12];
          const middlePip = landmarks[10];
          const ringTip = landmarks[16];
          const ringPip = landmarks[14];
          const pinkyTip = landmarks[20];
          const pinkyPip = landmarks[18];

          // Finger extension calculations
          const isIndexExtended = indexTip.y < indexPip.y;
          const isMiddleExtended = middleTip.y < middlePip.y;
          const isRingExtended = ringTip.y < ringPip.y;
          const isPinkyExtended = pinkyTip.y < pinkyPip.y;

          // Coordinates on the mirrored canvas
          const mirrorX = indexTip.x * canvasWidth;
          const mirrorY = indexTip.y * canvasHeight;

          // Unmirrored coordinate for UI interaction overlay
          const unmirrorX = (1 - indexTip.x) * canvasWidth;
          const unmirrorY = indexTip.y * canvasHeight;

          // Mode 1: All fingers open -> Commit/Release current active shape
          const isOpenHand = isIndexExtended && isMiddleExtended && isRingExtended && isPinkyExtended;

          // Mode 2: Two fingers extended (Index + Middle) -> Selection & Hover Mode
          const isSelectionMode = isIndexExtended && isMiddleExtended && !isRingExtended && !isOpenHand;

          // Mode 3: Single index finger extended -> Drawing / Shape Dragging Mode
          const isDrawMode = isIndexExtended && !isMiddleExtended && !isRingExtended;

          if (isOpenHand) {
            // Commit shape if one was being dragged
            if (state.shapeStartPoint && (state.currentTool === "rect" || state.currentTool === "circ")) {
              renderShape(
                paintCtx,
                state.currentTool,
                state.shapeStartPoint.x,
                state.shapeStartPoint.y,
                mirrorX,
                mirrorY,
                state.currentColor,
                state.brushSize
              );
              saveHistoryState();
              state.shapeStartPoint = null;
              showToast("Shape committed", "fa-shapes", "text-blue-400");
            }
            state.lastPoint = null;
            updateCursor(unmirrorX, unmirrorY, "Standby");
            updateStatusUI("Hand Open", state.currentColor);

          } else if (isSelectionMode) {
            // Selection mode commits in-progress shape
            if (state.shapeStartPoint) {
              renderShape(
                paintCtx,
                state.currentTool,
                state.shapeStartPoint.x,
                state.shapeStartPoint.y,
                mirrorX,
                mirrorY,
                state.currentColor,
                state.brushSize
              );
              saveHistoryState();
              state.shapeStartPoint = null;
            }

            state.lastPoint = null;
            updateCursor(unmirrorX, unmirrorY, "Selection");
            updateStatusUI("Selection", state.currentColor);
            handleSelectionHover(unmirrorX, unmirrorY);

            // Draw a subtle connecting guide between index and middle finger
            const midMirrorX = middleTip.x * canvasWidth;
            const midMirrorY = middleTip.y * canvasHeight;
            previewCtx.save();
            previewCtx.strokeStyle = "rgba(168, 85, 247, 0.6)";
            previewCtx.lineWidth = 3;
            previewCtx.beginPath();
            previewCtx.moveTo(mirrorX, mirrorY);
            previewCtx.lineTo(midMirrorX, midMirrorY);
            previewCtx.stroke();
            previewCtx.restore();

          } else if (isDrawMode) {
            // Check if fingertip is outside top toolbar safety zone
            if (unmirrorY > 110) {
              if (state.currentTool === "free" || state.currentTool === "eraser") {
                const isEraser = state.currentTool === "eraser";
                const size = isEraser ? state.eraserSize : state.brushSize;
                const color = isEraser ? "#000000" : state.currentColor;

                if (state.lastPoint) {
                  drawStroke(state.lastPoint.x, state.lastPoint.y, mirrorX, mirrorY, color, size, isEraser);
                }
                state.lastPoint = { x: mirrorX, y: mirrorY };
                updateCursor(unmirrorX, unmirrorY, "Drawing");
                updateStatusUI(isEraser ? "Erasing" : "Drawing", state.currentColor);

              } else if (state.currentTool === "rect" || state.currentTool === "circ") {
                if (!state.shapeStartPoint) {
                  state.shapeStartPoint = { x: mirrorX, y: mirrorY };
                }

                // Render real-time live preview on the preview canvas
                renderShape(
                  previewCtx,
                  state.currentTool,
                  state.shapeStartPoint.x,
                  state.shapeStartPoint.y,
                  mirrorX,
                  mirrorY,
                  state.currentColor,
                  state.brushSize
                );

                updateCursor(unmirrorX, unmirrorY, "Shape");
                updateStatusUI(`Preview: ${state.currentTool.toUpperCase()}`, state.currentColor);
              }
            } else {
              // Hovering inside the header zone
              updateCursor(unmirrorX, unmirrorY, "Standby");
              updateStatusUI("Header Area", state.currentColor);
              state.lastPoint = null;
            }
          } else {
            // Unrecognized gesture or fist
            if (state.shapeStartPoint) {
              renderShape(
                paintCtx,
                state.currentTool,
                state.shapeStartPoint.x,
                state.shapeStartPoint.y,
                mirrorX,
                mirrorY,
                state.currentColor,
                state.brushSize
              );
              saveHistoryState();
              state.shapeStartPoint = null;
            }
            if (state.lastPoint) {
              saveHistoryState();
              state.lastPoint = null;
            }
            updateCursor(unmirrorX, unmirrorY, "Standby");
            updateStatusUI("Ready", state.currentColor);
          }

        } else {
          // No hand detected
          if (state.lastPoint || state.shapeStartPoint) {
            saveHistoryState();
            state.lastPoint = null;
            state.shapeStartPoint = null;
          }
          updateCursor(null, null, "Standby");
          updateStatusUI("Searching Hand...", state.currentColor);
        }
      }

      animFrameId = requestAnimationFrame(processLoop);
    }
  </script>
</body>
</html>
