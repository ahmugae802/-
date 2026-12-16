<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>스파이더맨 자동 리필 웹슈터 3D 조립 시뮬레이터</title>
<style>
  :root {
    --bg-color: #12151e;
    --panel-bg: rgba(24, 29, 41, 0.92);
    --text-color: #f0f4f8;
    --border-color: #2e374d;
    --accent-color: #e62429;
    --accent-hover: #ff3b40;
    --btn-bg: #252c3d;
    --btn-hover: #333c52;
    --success-color: #2ea043;
  }

  body.light-mode {
    --bg-color: #e9eef5;
    --panel-bg: rgba(255, 255, 255, 0.94);
    --text-color: #1a202c;
    --border-color: #cbd5e1;
    --accent-color: #d91e24;
    --accent-hover: #b81419;
    --btn-bg: #f1f5f9;
    --btn-hover: #e2e8f0;
    --success-color: #16a34a;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Malgun Gothic', sans-serif; }
  body { background-color: var(--bg-color); color: var(--text-color); overflow: hidden; transition: background 0.3s, color 0.3s; }

  #canvas-container { width: 100vw; height: 100vh; display: block; cursor: grab; touch-action: none; }
  #canvas-container:active { cursor: grabbing; }

  /* 상단 툴바 */
  #top-bar {
    position: fixed; top: 15px; left: 15px; right: 330px;
    background: var(--panel-bg); border: 1px solid var(--border-color);
    border-radius: 12px; padding: 12px 18px;
    display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 10px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.25); z-index: 10;
  }
  .title-area h1 { font-size: 18px; font-weight: bold; color: var(--accent-color); }
  .title-area p { font-size: 12px; opacity: 0.8; margin-top: 2px; }

  .controls-area { display: flex; gap: 8px; flex-wrap: wrap; }
  button {
    background: var(--btn-bg); color: var(--text-color); border: 1px solid var(--border-color);
    padding: 8px 12px; border-radius: 8px; font-size: 13px; font-weight: bold;
    cursor: pointer; transition: all 0.15s;
  }
  button:hover:not(:disabled) { background: var(--btn-hover); transform: translateY(-1px); }
  button:disabled { opacity: 0.4; cursor: not-allowed; }
  button.primary { background: var(--accent-color); color: #fff; border: none; }
  button.primary:hover:not(:disabled) { background: var(--accent-hover); }
  button.fire-btn { background: var(--success-color); color: #fff; border: none; }

  /* 오른쪽 부품 옵션 패널 */
  #side-panel {
    position: fixed; top: 15px; right: 15px; bottom: 15px; width: 300px;
    background: var(--panel-bg); border: 1px solid var(--border-color);
    border-radius: 12px; padding: 16px;
    display: flex; flex-direction: column;
    box-shadow: 0 8px 24px rgba(0,0,0,0.25); z-index: 10;
  }
  #side-panel h2 { font-size: 16px; margin-bottom: 6px; border-bottom: 1px solid var(--border-color); padding-bottom: 8px; }
  .guide-box {
    background: rgba(230, 36, 41, 0.12); border-left: 4px solid var(--accent-color);
    padding: 10px; border-radius: 6px; font-size: 12.5px; line-height: 1.45; margin-bottom: 12px;
  }

  #parts-list { flex: 1; overflow-y: auto; display: flex; flex-direction: column; gap: 8px; padding-right: 4px; }
  .part-item {
    display: flex; align-items: center; justify-content: space-between;
    padding: 10px 12px; border-radius: 8px; border: 1px solid var(--border-color);
    background: var(--btn-bg); cursor: pointer; transition: 0.15s;
  }
  .part-item:hover:not(.installed):not(.locked) { border-color: var(--accent-color); transform: translateX(-2px); }
  .part-item.installed { opacity: 0.55; border-color: var(--success-color); cursor: default; }
  .part-item.next-step { border: 2px solid var(--accent-color); box-shadow: 0 0 10px rgba(230,36,41,0.25); }
  .part-info { display: flex; flex-direction: column; }
  .part-name { font-size: 13.5px; font-weight: bold; }
  .part-desc { font-size: 11px; opacity: 0.75; margin-top: 2px; }
  .part-badge {
    font-size: 11px; padding: 3px 7px; border-radius: 12px; font-weight: bold;
    background: var(--border-color); white-space: nowrap;
  }
  .part-item.installed .part-badge { background: var(--success-color); color: #fff; }
  .part-item.next-step .part-badge { background: var(--accent-color); color: #fff; }

  /* 하단 조작법 힌트 */
  #bottom-hint {
    position: fixed; bottom: 15px; left: 15px;
    background: var(--panel-bg); border: 1px solid var(--border-color);
    padding: 8px 14px; border-radius: 8px; font-size: 12px; opacity: 0.85;
  }

  /* 모바일 화면 대응 */
  @media (max-width: 768px) {
    #top-bar { right: 15px; }
    #side-panel { top: auto; left: 15px; right: 15px; bottom: 15px; width: auto; height: 38vh; }
    #bottom-hint { display: none; }
  }
</style>
</head>
<body>

<div id="top-bar">
  <div class="title-area">
    <h1>🕷️ 자동 리필 웹슈터 3D 조립실</h1>
    <p id="status-text">부품을 순서대로 클릭해서 웹슈터를 완성해 보세요!</p>
  </div>
  <div class="controls-area">
    <button id="btn-reset" class="primary">🔄 전체 리셋 (분해)</button>
    <button id="btn-undo" disabled>↩️ 되돌리기</button>
    <button id="btn-redo" disabled>↪️ 돌아가기</button>
    <button id="btn-theme">☀️ 라이트모드</button>
    <button id="btn-fire" class="fire-btn" style="display:none;">🚀 발사 & 자동리필 테스트!</button>
  </div>
</div>

<div id="side-panel">
  <h2>🧰 부품 옵션 (조립 순서)</h2>
  <div class="guide-box" id="step-guide">
    <strong>[전체 리셋]</strong>을 누르면 분해됩니다. 현재 완성된 모습을 먼저 돌려보며 구조를 살펴보세요!
  </div>
  <div id="parts-list"></div>
</div>

<div id="bottom-hint">
  🖱️ <b>왼쪽 드래그:</b> 360도 회전 | <b>휠 스크롤:</b> 확대/축소 | <b>오른쪽 드래그:</b> 화면 이동
</div>

<div id="canvas-container"></div>

<!-- 실제 동작하는 Three.js 및 OrbitControls CDN -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>

<script>
// 1. 기본 3D 씬 설정
const container = document.getElementById('canvas-container');
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x12151e);

const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
camera.position.set(14, 12, 18);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(window.devicePixelRatio);
renderer.shadowMap.enabled = true;
container.appendChild(renderer.domElement);

const controls = new THREE.OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.dampingFactor = 0.07;

// 조명 설정
const ambientLight = new THREE.AmbientLight(0xffffff, 0.7);
scene.add(ambientLight);

const dirLight = new THREE.DirectionalLight(0xffffff, 0.85);
dirLight.position.set(15, 25, 15);
dirLight.castShadow = true;
scene.add(dirLight);

const gridHelper = new THREE.GridHelper(30, 30, 0x3a4560, 0x222838);
gridHelper.position.y = -3.2;
scene.add(gridHelper);

// 2. 부품 데이터 정의 (조립 순서대로)
const PARTS_DATA = [
  { id: 'wristBand', name: '1. 손목 고정 밴드', desc: '팔목에 착용하는 기본 받침대', guide: '가장 먼저 손목에 감는 팔찌(밴드)를 놓아주세요.' },
  { id: 'paperCup', name: '2. 종이컵 하우징', desc: '자동 리필 장치를 고정하는 집', guide: '손목 밴드 뒤쪽에 자른 종이컵 받침대를 고정합니다.' },
  { id: 'toothpick', name: '3. 이쑤시개 고정축', desc: '종이컵 양옆을 관통하는 축', guide: '종이컵 양옆 구멍에 이쑤시개를 끼워 움직이지 않게 합니다.' },
  { id: 'recoilRubber', name: '4. 태엽 고무줄 (리필 엔진)', desc: '꼬였다 풀리며 줄을 감아주는 고무줄', guide: '이쑤시개 축을 감싸며 탄성을 만들어줄 노란 고무줄을 겁니다.' },
  { id: 'tapeSpool', name: '5. 테이프 심 (실감개)', desc: '고무줄 힘으로 회전하는 릴', guide: '태엽 고무줄 위에 다 쓴 테이프 심을 끼워 빙글빙글 돌게 만듭니다.' },
  { id: 'boardMarker', name: '6. 보드마카 발사통', desc: '총알이 직선으로 날아가게 돕는 관', guide: '손바닥 앞쪽에 속을 비운 보드마카 원통을 나란히 붙입니다.' },
  { id: 'launchRubber', name: '7. 발사 추진
