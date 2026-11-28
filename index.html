<!DOCTYPE html>  
<html lang="ja">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>おやこ Bridge</title>  
  <!-- QRコード読み取り用ライブラリ -->  
  <script src="https://cdn.jsdelivr.net/npm/jsqr@1.4.0/dist/jsQR.min.js"></script>  
  <style>  
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Helvetica Neue', Arial, sans-serif; }  
      
    body { background-color: #fdf8f2; color: #443831; height: 100vh; display: flex; justify-content: center; align-items: center; overflow: hidden; transition: background-color 0.3s; }  
    body.theme-parent { background-color: #fef6ee !important; }  
  
    .app-container { width: 100%; max-width: 440px; height: 100%; max-height: 860px; background: #fff; border-radius: 0; box-shadow: 0 4px 20px rgba(220,150,100,0.12); padding: 15px; display: flex; flex-direction: column; position: relative; border: 1px solid #f3e5d8; }  
    @media(min-width: 450px) { .app-container { border-radius: 20px; height: 95vh; } }  
      
    h1 { text-align: center; font-size: 1.3rem; margin-bottom: 12px; color: #d97706; }  
    body.theme-parent h1 { color: #c2410c; }  
  
    .hidden { display: none !important; }  
  
    .setup-screen-box { display: flex; flex-direction: column; justify-content: center; height: 100%; overflow-y: auto; padding: 5px; }  
    .setup-box { display: flex; flex-direction: column; gap: 8px; margin-top: 5px; }  
      
    label { font-size: 0.85rem; font-weight: bold; color: #57463a; text-align: left; }  
    input, select, textarea { width: 100%; padding: 10px; border-radius: 10px; border: 1.5px solid #e2d1c3; font-size: 0.95rem; background-color: #fffdf9; color: #443831; }  
    input:focus, select:focus, textarea:focus { outline: none; border-color: #f59e0b; }  
      
    .btn-main { background-color: #f59e0b; color: white; border: none; padding: 12px; border-radius: 10px; font-size: 1rem; font-weight: bold; cursor: pointer; text-align: center; width: 100%; box-shadow: 0 2px 6px rgba(245,158,11,0.25); }  
    body.theme-parent .btn-main { background-color: #ea580c; box-shadow: 0 2px 6px rgba(234,88,12,0.25); }  
    .btn-main:active { transform: scale(0.98); }  
    .btn-main:disabled { opacity: 0.6; cursor: not-allowed; }  
  
    .btn-sub-outline { background-color: #ffffff; color: #d97706; border: 2px solid #f59e0b; padding: 12px; border-radius: 10px; font-size: 1rem; font-weight: bold; cursor: pointer; text-align: center; width: 100%; }  
    body.theme-parent .btn-sub-outline { color: #ea580c; border-color: #ea580c; }  
    .btn-sub-outline:active { transform: scale(0.98); }  
  
    .top-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; padding-bottom: 6px; border-bottom: 2px solid #fdf2e9; }  
    .settings-icon-btn { background: #fae8d4; color: #854d0e; border: none; padding: 7px 10px; border-radius: 8px; font-size: 0.8rem; font-weight: bold; cursor: pointer; white-space: nowrap; }  
    .copy-btn { background: #2563eb; color: #fff; border: none; padding: 6px 10px; border-radius: 6px; font-size: 0.8rem; cursor: pointer; white-space: nowrap; font-weight: bold; }  
    .line-btn { background: #06c755; color: #fff; border: none; padding: 6px 10px; border-radius: 6px; font-size: 0.8rem; cursor: pointer; white-space: nowrap; font-weight: bold; text-decoration: none; display: inline-block; text-align: center; }  
  
    .icon-action-btn { background: #fef3c7; border: 1.5px solid #f59e0b; color: #b45309; border-radius: 8px; padding: 6px 10px; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; flex-shrink: 0; }  
    .icon-action-btn:active { background: #fde68a; }  
    .icon-svg { width: 22px; height: 22px; fill: currentColor; display: block; }  
  
    .disaster-info-card { background: #fff5f5; border: 2px solid #feb2b2; border-radius: 10px; padding: 8px 10px; margin-bottom: 6px; font-size: 0.8rem; color: #9b2c2c; max-height: 85px; overflow-y: auto; }  
    .main-content { flex: 1; display: flex; flex-direction: column; gap: 6px; overflow: hidden; }  
  
    .msg-section { background: #fffaf5; border: 2px solid #fde68a; border-radius: 12px; padding: 8px; text-align: center; }  
    .section-title { font-size: 0.88rem; font-weight: bold; color: #d97706; margin-bottom: 4px; }  
    .msg-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-top: 4px; }  
    .btn-msg { background: #fff; border: 2px solid #fcd34d; color: #78350f; padding: 7px 4px; border-radius: 8px; font-size: 0.82rem; font-weight: bold; cursor: pointer; }  
      
    .action-grid { display: grid; grid-template-columns: 1fr; gap: 6px; }  
    .action-card { background: #fffaf5; border: 2px solid #fde68a; border-radius: 12px; padding: 8px; text-align: center; cursor: pointer; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px; }  
    .action-card span:last-child { font-size: 0.88rem; font-weight: bold; color: #78350f; }  
  
    .btn-sos { background-color: #ef4444; color: white; width: 100%; padding: 11px; border: none; border-radius: 10px; font-size: 0.95rem; font-weight: bold; cursor: pointer; margin-top: auto; box-shadow: 0 2px 6px rgba(239,68,68,0.25); }  
    .log-container { flex: 1; overflow-y: auto; border: 1.5px solid #f3e5d8; border-radius: 10px; padding: 8px; background: #fffdfb; margin-top: 2px; display: flex; flex-direction: column; gap: 6px; }  
    .log-card { background: #fff; padding: 8px 10px; border-radius: 8px; font-size: 0.8rem; box-shadow: 0 1px 3px rgba(0,0,0,0.04); max-width: 85%; width: fit-content; }  
    .log-card.my-message { margin-left: auto; margin-right: 0; border-right: 4px solid #f59e0b; background-color: #fffbeb; text-align: right; }  
    body.theme-parent .log-card.my-message { border-right-color: #ea580c; background-color: #fff7ed; }  
    .log-card.partner-message { margin-left: 0; margin-right: auto; border-left: 4px solid #cbd5e1; background-color: #fff; text-align: left; }  
    .log-card.sos { border-color: #ef4444 !important; background: #fef2f2 !important; width: 100% !important; text-align: center !important; margin: 0 auto !important; }  
  
    .tag { font-size: 0.7rem; padding: 2px 5px; border-radius: 4px; font-weight: bold; display: inline-block; }  
    .tag-me { background: #fef3c7; color: #b45309; }  
    body.theme-parent .tag-me { background: #ffedd5; color: #c2410c; }  
    .tag-partner { background: #f1f5f9; color: #475569; }  
  
    .modal { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); display: flex; justify-content: center; align-items: center; z-index: 30; }  
    .modal-content { background: white; padding: 20px; border-radius: 16px; width: 92%; max-width: 400px; text-align: center; max-height: 90vh; overflow-y: auto; box-shadow: 0 10px 25px rgba(0,0,0,0.15); }  
      
    .checkbox-group { display: flex; flex-direction: column; gap: 6px; margin: 8px 0; text-align: left; }  
    .checkbox-item { display: flex; align-items: center; gap: 6px; font-size: 0.95rem; }  
    .checkbox-item input { width: auto; }  
  
    .settings-list { display: flex; flex-direction: column; text-align: left; margin: 8px 0; }  
    .settings-item { display: flex; justify-content: space-between; align-items: center; padding: 12px 10px; border-bottom: 1px solid #f3e5d8; cursor: pointer; font-size: 0.92rem; font-weight: 500; color: #443831; background: #fff; }  
    .report-box { background: #fff; border: 1.5px solid #fde68a; border-radius: 10px; padding: 10px; min-height: 55px; max-height: 90px; overflow-y: auto; font-size: 0.9rem; font-weight: bold; text-align: center; display: flex; flex-direction: column; justify-content: center; }  
    .photo-grid-box { background: #fff; border: 1.5px solid #fde68a; border-radius: 10px; padding: 6px; max-height: 110px; overflow-y: auto; display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; }  
    .photo-thumb { width: 100%; aspect-ratio: 1; object-fit: cover; border-radius: 0px; cursor: pointer; border: 1px solid #fde68a; display: block; }  
  </style>  
</head>  
<body>  
  
<div class="app-container">  
  
  <input type="file" id="directCameraInput" accept="image/*" capture="environment" style="display:none;" onchange="handleDirectPhoto(this)">  
  
  <!-- カメラリアルタイムスキャン用モーダル -->  
  <div id="qrScannerModal" class="modal hidden" style="background:rgba(0,0,0,0.85); z-index:90;">  
    <div class="modal-content" style="background:#1e293b; color:#fff; border:2px solid #f59e0b;">  
      <h3 style="margin-bottom:8px; color:#f59e0b;">QRコードを読み取る</h3>  
      <p style="font-size:0.8rem; color:#cbd5e1; margin-bottom:10px;">グループのQRコードをカメラの枠内に映してください</p>  
      <div style="position:relative; width:100%; max-width:280px; margin:0 auto; aspect-ratio:1; background:#000; border-radius:10px; overflow:hidden; border:2px solid #f59e0b;">  
        <video id="qrVideo" autoplay playsinline muted style="width:100%; height:100%; object-fit:cover;"></video>  
        <canvas id="qrCanvas" style="display:none;"></canvas>  
      </div>  
      <div id="qrScanStatus" style="font-size:0.85rem; color:#fde68a; margin:10px 0; font-weight:bold;">カメラを起動中...</div>  
        
      <div style="display:flex; flex-direction:column; gap:8px; margin-top:8px;">  
        <button type="button" class="btn-main" style="background:#64748b;" onclick="closeQrScanner()">閉じる</button>  
      </div>  
    </div>  
  </div>  
  
  <!-- 写真拡大モーダル -->  
  <div id="photoZoomModal" class="modal hidden" onclick="closePhotoZoomModal()">  
    <div style="position:relative; max-width:90%; max-height:90%; background:#fff; padding:10px; border-radius:0px;" onclick="event.stopPropagation()">  
      <div id="zoomPhotoContainer" style="display:flex; justify-content:center; align-items:center;"></div>  
      <div id="zoomPhotoMeta" style="position:absolute; top:18px; left:18px; background:rgba(0,0,0,0.75); color:#fff; font-size:0.85rem; padding:5px 10px; border-radius:4px; white-space:nowrap;"></div>  
    </div>  
  </div>  
  
  <!-- 大きなQRコード表示モーダル -->  
  <div id="qrDisplayModal" class="modal hidden" style="z-index:90;">  
    <div class="modal-content">  
      <h3 style="margin-bottom:6px; color:#d97706;">グループ招待QRコード</h3>  
      <p style="font-size:0.82rem; color:#57463a; margin-bottom:12px;">このQRコードを家族のカメラで読み取ると、自動でグループIDが入力されます</p>  
      <div style="background:#fff; padding:12px; border-radius:12px; display:inline-block; border:2px solid #fde68a; margin-bottom:10px;">  
        <img id="qrDisplayImage" src="" alt="招待QRコード" style="width:210px; height:210px; display:block;">  
      </div>  
      <div style="font-size:0.95rem; font-weight:bold; color:#d97706; margin-bottom:14px;" id="qrModalGroupIdText"></div>  
      <button type="button" class="btn-main" onclick="closeQrDisplayModal()">閉じる</button>  
    </div>  
  </div>  
  
  <!-- 1. 初期設定・ログイン・グループ選択画面 -->  
  <div id="setupScreen" class="setup-screen-box">  
      
    <!-- ログイン画面 -->  
    <div id="loginFormBox" class="setup-box">  
      <h1>おやこ Bridge ログイン</h1>  
      <label>個別ID または 名前</label>  
      <input type="text" id="loginIdOrName" placeholder="例: ID_1A2B3C / ちはる">  
  
      <label>パスワード</label>  
      <input type="password" id="loginPassword" placeholder="パスワードを入力">  
  
      <div style="display:flex; flex-direction:column; gap:8px; margin-top: 10px;">  
        <button type="button" class="btn-main" id="loginBtn" onclick="handleLogin()">ログインする</button>  
        <button type="button" class="btn-sub-outline" onclick="switchView('register')">新規登録はこちら</button>  
      </div>  
    </div>  
  
    <!-- 新規登録画面 -->  
    <div id="registerFormBox" class="setup-box hidden">  
      <h1>おやこ Bridge 新規登録</h1>  
      <label>名前</label>  
      <input type="text" id="initName" placeholder="">  
  
      <label>ログイン用パスワード</label>  
      <input type="password" id="initPassword" placeholder="パスワードを入力">  
  
      <label>あなたの役割</label>  
      <select id="initRole" onchange="toggleRoleSetupUI()">  
        <option value="child">子側（見守られる側）</option>  
        <option value="parent">親側（見守る側）</option>  
      </select>  
  
      <label>グループ連携方法</label>  
      <select id="initGroupMode" onchange="toggleGroupModeInput()">  
        <option value="create">新しくグループを作成する</option>  
        <option value="join">既存のグループに参加する</option>  
      </select>  
  
      <div id="joinIdBox" class="hidden">  
        <label>グループIDを入力</label>  
        <div style="display:flex; gap:6px; align-items:center;">  
          <input type="text" id="initGroupId" placeholder="例: GRP_1A2B3C" style="flex:1;">  
          <button type="button" class="icon-action-btn" title="QRコードを読み取る" onclick="openQrScanner('initGroupId')">  
            <svg class="icon-svg" viewBox="0 0 24 24"><path d="M3 9V5a2 2 0 0 1 2-2h4v2H5v4H3m18 0V5a2 2 0 0 0-2-2h-4v2h4v4h2M3 15v4a2 2 0 0 0 2 2h4v-2H5v-4H3m18 0v4a2 2 0 0 1-2 2h-4v-2h4v-4h2M7 7h10v10H7V7Z"/></svg>  
          </button>  
        </div>  
      </div>  
  
      <div id="regionSetupBox">  
        <label>お住まいの地域</label>  
        <div style="display:flex; gap:6px;">  
          <input type="text" id="initRegion" placeholder="例: 東京都新宿区">  
          <button type="button" class="settings-icon-btn" onclick="fetchCurrentLocation('initRegion')">現在地から取得</button>  
        </div>  
      </div>  
  
      <div style="display:flex; flex-direction:column; gap:8px; margin-top: 8px;">  
        <button type="button" class="btn-main" id="registerBtn" onclick="registerUser()">新規登録してはじめる</button>  
        <button type="button" class="btn-sub-outline" onclick="switchView('login')">ログイン画面に戻る</button>  
      </div>  
    </div>  
  
    <!-- グループ脱退後の再選択画面 -->  
    <div id="rejoinGroupBox" class="setup-box hidden">  
      <h1>グループの選択</h1>  
      <p style="font-size:0.88rem; color:#57463a; text-align:center; margin-bottom:6px;">  
        アカウント情報（<strong id="rejoinUserNameDisplay"></strong> / <span id="rejoinUserIdDisplay"></span>）は保持されています。<br>新しいグループを作成するか、既存のグループに参加してください。  
      </p>  
  
      <label>グループ連携方法</label>  
      <select id="rejoinGroupMode" onchange="toggleRejoinGroupModeInput()">  
        <option value="create">新しくグループを作成する</option>  
        <option value="join">既存のグループに参加する</option>  
      </select>  
  
      <div id="rejoinJoinIdBox" class="hidden">  
        <label>グループIDを入力</label>  
        <div style="display:flex; gap:6px; align-items:center;">  
          <input type="text" id="rejoinGroupIdInput" placeholder="例: GRP_1A2B3C" style="flex:1;">  
          <button type="button" class="icon-action-btn" title="QRコードを読み取る" onclick="openQrScanner('rejoinGroupIdInput')">  
            <svg class="icon-svg" viewBox="0 0 24 24"><path d="M3 9V5a2 2 0 0 1 2-2h4v2H5v4H3m18 0V5a2 2 0 0 0-2-2h-4v2h4v4h2M3 15v4a2 2 0 0 0 2 2h4v-2H5v-4H3m18 0v4a2 2 0 0 1-2 2h-4v-2h4v-4h2M7 7h10v10H7V7Z"/></svg>  
          </button>  
        </div>  
      </div>  
  
      <div style="display:flex; flex-direction:column; gap:8px; margin-top: 10px;">  
        <button type="button" class="btn-main" onclick="submitRejoinGroup()">この内容でグループに入る</button>  
        <button type="button" class="settings-icon-btn" style="background:#fee2e2; color:#991b1b; border:1px solid #fca5a5; width:100%; padding:10px;" onclick="logoutApp()">ログアウトする</button>  
      </div>  
    </div>  
  
  </div>  
  
  <!-- 初回チュートリアル（機能紹介）モーダル -->  
  <div id="tutorialModal" class="modal hidden" style="z-index:60; background:rgba(0,0,0,0.8);">  
    <div class="modal-content" style="border:3px solid #f59e0b; text-align:left;">  
      <h3 style="text-align:center; color:#d97706; margin-bottom:10px;">おやこ Bridge へようこそ！</h3>  
      <p style="font-size:0.88rem; color:#443831; line-height:1.5; margin-bottom:10px;">  
        離れて暮らす家族や親子間で、安心のコミュニケーションができます。主な機能をご紹介します：  
      </p>  
      <ul style="font-size:0.85rem; color:#57463a; padding-left:18px; display:flex; flex-direction:column; gap:6px; margin-bottom:14px;">  
        <li><strong>メッセージ・体調報告：</strong>日々の体調や「いま何してる？」などの質問を簡単に送り合えます。</li>  
        <li><strong>写真共有：</strong>日常の写真を投稿してアルバムのように共有できます（タップで拡大表示可能）。</li>  
        <li><strong>災害・防犯・緊急SOS：</strong>地域情報の確認や、緊急時の位置情報付きSOS送信ができます。</li>  
      </ul>  
      <button type="button" class="btn-main" onclick="closeTutorialModal()">さっそくはじめる</button>  
    </div>  
  </div>  
  
  <!-- 2. メインアプリ画面 -->  
  <div id="mainScreen" class="hidden main-content">  
      
    <div class="top-bar">  
      <div>  
        <span id="userNameDisplay" style="font-weight:bold; font-size:1.05rem; color:#443831;"></span>  
        <span id="headerGroupNameDisplay" style="font-size:0.8rem; background:#fae8d4; color:#854d0e; padding:2px 6px; border-radius:6px; margin-left:6px; font-weight:bold;"></span>  
      </div>  
      <div style="display:flex; gap:4px;">  
        <button type="button" class="settings-icon-btn" onclick="openGroupModal()">グループ</button>  
        <button type="button" class="settings-icon-btn" onclick="openSettings()">設定</button>  
      </div>  
    </div>  
  
    <div class="disaster-info-card">  
      <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:4px;">  
        <strong>[地域ごとの災害・防犯情報]</strong>  
        <button type="button" style="background:none; border:none; color:#c53030; font-weight:bold; cursor:pointer; font-size:0.75rem;" onclick="triggerDisasterSimulation()">[安否テスト]</button>  
      </div>  
      <div id="disasterInfoList" style="line-height:1.4;">  
        地域情報を読み込み中...  
      </div>  
    </div>  
  
    <!-- 子側メインUI -->  
    <div id="childUI" class="main-content hidden">  
      <div class="msg-section">  
        <div id="msgSectionTitle" class="section-title">メッセージ</div>  
        <div id="childMsgDisplay" style="font-size:0.88rem; color:#57463a; margin-bottom:4px;">メッセージはありません</div>  
        <div id="msgOptionsContainer" class="msg-grid"></div>  
      </div>  
  
      <div class="action-grid">  
        <div class="action-card" onclick="triggerCamera()">  
          <span style="font-size: 0.95rem; font-weight: bold;">[写真送信]</span>  
          <span>写真を送信</span>  
        </div>  
      </div>  
  
      <div style="font-size: 0.78rem; font-weight: bold; color: #555; margin-top: 2px;">履歴</div>  
      <div class="log-container" id="childLogList">  
        <p style="color:#aaa; text-align:center; font-size:0.85rem;">読み込み中...</p>  
      </div>  
  
      <button type="button" class="btn-sos" onclick="sendSOSWithLocation()">緊急SOS（位置情報送信）</button>  
    </div>  
  
    <!-- 親側メインUI -->  
    <div id="parentUI" class="main-content hidden">  
      <div class="msg-section" style="border-color: #fde68a; background: #fffaf5;">  
        <div class="section-title" style="color: #c2410c;">体調報告</div>  
        <div id="parentHealthReportBox" class="report-box">  
          まだ体調報告がありません  
        </div>  
      </div>  
  
      <div class="msg-section" style="border-color: #fde68a; background: #fffaf5;">  
        <div class="section-title" style="color: #c2410c;">写真</div>  
        <div id="parentPhotoGridBox" class="photo-grid-box">  
          <span style="grid-column: span 4; color:#888; font-size:0.8rem; text-align:center;">写真はありません</span>  
        </div>  
      </div>  
  
      <div class="action-grid">  
        <div class="action-card" onclick="openParentMessageModal()" style="border-color: #fde68a; background: #fffaf5;">  
          <span style="font-size: 0.95rem; font-weight: bold; color: #c2410c;">[メッセージを送信]</span>  
          <span>子どもへ質問を送る</span>  
        </div>  
      </div>  
  
      <div style="font-size: 0.78rem; font-weight: bold; color: #555; margin-top: 2px;">履歴</div>  
      <div class="log-container" id="parentLogList">  
        <p style="color:#aaa; text-align:center; font-size:0.85rem;">まだ履歴はありません</p>  
      </div>  
    </div>  
  
  </div>  
  
</div>  
  
<!-- 親側のメッセージ送信モーダル -->  
<div id="parentMessageModal" class="modal hidden" style="z-index:45;">  
  <div class="modal-content" style="border: 2px solid #fde68a; background: #fffaf5;">  
    <h3 style="margin-bottom:10px; color:#c2410c;">メッセージを送信</h3>  
    <div class="setup-box" style="text-align:left;">  
      <label style="font-size:0.85rem;">送信先の子ども:</label>  
      <select id="parentTargetChildSelect" style="padding:7px; font-size:0.9rem; margin-bottom:6px;">  
        <option value="ALL">すべての子ども</option>  
      </select>  
  
      <label style="font-size:0.85rem; margin-top:4px;">質問を選んで送信:</label>  
      <div id="parentMsgOptionsContainer" class="msg-grid" style="margin-bottom:12px;"></div>  
  
      <button type="button" class="settings-icon-btn" style="background:#e2e8f0; width:100%; padding:10px;" onclick="closeParentMessageModal()">閉じる</button>  
    </div>  
  </div>  
</div>  
  
<!-- 3. 健康報告ポップアップ -->  
<div id="dailyHealthModal" class="modal hidden" style="background:rgba(0,0,0,0.8); z-index:40;">  
  <div class="modal-content" style="background:#fff; border: 3px solid #f59e0b;">  
    <h3 style="margin-bottom:8px; color:#d97706; font-size:1.2rem;">本日の健康報告</h3>  
    <p style="font-size:0.9rem; color:#443831; margin-bottom:15px;">今日の体調を教えてください。</p>  
    <div style="display:flex; flex-direction:column; gap:10px;">  
      <button type="button" class="btn-main" style="background:#f59e0b; padding:16px; font-size:1.2rem;" onclick="submitDailyHealth('元気')">元気</button>  
      <button type="button" class="btn-main" style="background:#ea580c; padding:16px; font-size:1.2rem;" onclick="openShindoiModalFromPopup()">しんどい</button>  
    </div>  
  </div>  
</div>  
  
<!-- 4. グループ情報モーダル -->  
<div id="groupModal" class="modal hidden">  
  <div class="modal-content">  
    <h3 style="margin-bottom:10px; color:#d97706;">グループ情報</h3>  
    <div class="setup-box" style="text-align:left;">  
      <div style="background:#fffaf5; padding:10px; border-radius:8px; border:1px solid #fde68a; display:flex; justify-content:space-between; align-items:center;">  
        <div>  
          <div style="font-size:0.75rem; color:#854d0e; font-weight:bold;">グループID（招待用）</div>  
          <div id="groupModalIdDisplay" style="font-size:0.95rem; font-weight:bold; color:#d97706;"></div>  
        </div>  
        <div style="display:flex; gap:6px; align-items:center;">  
          <button type="button" class="icon-action-btn" title="QRコードを表示" onclick="openQrDisplayModal()">  
            <svg class="icon-svg" viewBox="0 0 24 24"><path d="M3 9V5a2 2 0 0 1 2-2h4v2H5v4H3m18 0V5a2 2 0 0 0-2-2h-4v2h4v4h2M3 15v4a2 2 0 0 0 2 2h4v-2H5v-4H3m18 0v4a2 2 0 0 1-2 2h-4v-2h4v-4h2M7 7h10v10H7V7Z"/></svg>  
          </button>  
          <a id="lineInviteBtn" href="#" target="_blank" class="line-btn">LINEで招待</a>  
        </div>  
      </div>  
  
      <label>グループ名</label>  
      <div style="display:flex; gap:6px; align-items:center;">  
        <input type="text" id="groupModalNameInput" placeholder="グループ名を入力" style="flex:1; min-width:0;">  
        <button type="button" class="btn-main" style="width:auto; min-width:64px; flex-shrink:0; padding:9px 14px; font-size:0.85rem; white-space:nowrap;" onclick="saveGroupName()">保存</button>  
      </div>  
  
      <label style="margin-top:6px;">グループメンバー</label>  
      <div id="membersListContainer" style="max-height:140px; overflow-y:auto; font-size:0.9rem; background:#fffaf5; padding:8px; border-radius:8px; border:1px solid #fde68a;">  
        読み込み中...  
      </div>  
  
      <button type="button" class="settings-icon-btn" style="background:#fee2e2; color:#991b1b; border:1px solid #fca5a5; width:100%; margin-top:8px; padding:10px;" onclick="handleLeaveGroup()">グループを脱退する</button>  
      <button type="button" class="settings-icon-btn" style="background:#e2e8f0; width:100%; margin-top:4px; padding:8px;" onclick="closeGroupModal()">閉じる</button>  
    </div>  
  </div>  
</div>  
  
<!-- 5. 災害時自動安否確認モーダル -->  
<div id="disasterCheckModal" class="modal hidden" style="background:rgba(239,68,68,0.85);">  
  <div class="modal-content" style="border: 4px solid #b91c1c;">  
    <h3 style="margin-bottom:8px; color:#dc2626; font-size:1.3rem;">安否確認のお願い</h3>  
    <p style="font-size:0.95rem; color:#333; margin-bottom:12px;">お住まいの地域で災害情報を感知しました。現在の状況を教えてください。</p>  
    <div style="display:flex; flex-direction:column; gap:10px;">  
      <button type="button" class="btn-main" style="background:#22c55e; padding:14px; font-size:1.1rem;" onclick="submitAnpi('無事')">無事です</button>  
      <button type="button" class="btn-main" style="background:#ef4444; padding:14px; font-size:1.1rem;" onclick="openDisasterDetailsModal()">被害あり / 助けが必要</button>  
    </div>  
  </div>  
</div>  
  
<!-- 被災詳細入力モーダル -->  
<div id="disasterDetailsModal" class="modal hidden">  
  <div class="modal-content">  
    <h3 style="margin-bottom:8px; color:#dc2626;">被害状況の詳細</h3>  
    <div class="checkbox-group">  
      <label class="checkbox-item"><input type="checkbox" name="anpiReason" value="ケガをしている"> ケガをしている</label>  
      <label class="checkbox-item"><input type="checkbox" name="anpiReason" value="自宅に被害がある"> 自宅に被害がある</label>  
      <label class="checkbox-item"><input type="checkbox" name="anpiReason" value="電気が止まっている"> 電気が止まっている</label>  
      <label class="checkbox-item"><input type="checkbox" name="anpiReason" value="身動きが取れない"> 身動きが取れない</label>  
    </div>  
    <textarea id="anpiFreeText" rows="2" placeholder="その他の詳細..." style="resize:none; padding:8px; margin-top:6px; width:100%; border-radius:8px; border:1px solid #ccc;"></textarea>  
      
    <label class="checkbox-item" style="margin-top:10px;">  
      <input type="checkbox" id="sendLocationCheck" checked> 現在地（GPS）を一緒に送信する  
    </label>  
  
    <div style="display:flex; gap:8px; margin-top:12px;">  
      <button type="button" class="btn-main" style="flex:1; background:#ef4444; padding:10px;" onclick="submitAnpiDetail()">詳細を送信する</button>  
      <button type="button" class="settings-icon-btn" style="flex:1; background:#cbd5e1; padding:10px;" onclick="closeAllModals()">キャンセル</button>  
    </div>  
  </div>  
</div>  
  
<!-- しんどい詳細入力モーダル -->  
<div id="shindoiModal" class="modal hidden" style="z-index:45;">  
  <div class="modal-content">  
    <h3 style="margin-bottom:10px; color:#c2410c;">しんどい状況の選択</h3>  
    <div class="checkbox-group">  
      <label class="checkbox-item"><input type="checkbox" name="shindoiReason" value="発熱"> 発熱がある</label>  
      <label class="checkbox-item"><input type="checkbox" name="shindoiReason" value="頭痛"> 頭痛がする</label>  
      <label class="checkbox-item"><input type="checkbox" name="shindoiReason" value="倦怠感"> 体がだるい・動けない</label>  
      <label class="checkbox-item"><input type="checkbox" name="shindoiReason" value="食欲不振"> 食欲がない</label>  
    </div>  
    <textarea id="shindoiFreeText" rows="2" placeholder="その他の詳細..." style="resize:none; padding:8px; margin-top:6px; width:100%; border-radius:8px; border:1px solid #ccc;"></textarea>  
    <div style="display:flex; gap:8px; margin-top:12px;">  
      <button type="button" class="btn-main" style="flex:1; background:#ef4444; padding:10px;" onclick="submitShindoi()">送信する</button>  
      <button type="button" class="settings-icon-btn" style="flex:1; background:#cbd5e1; padding:10px;" onclick="cancelShindoiToHealthPopup()">キャンセル</button>  
    </div>  
  </div>  
</div>  
  
<!-- 設定モーダル（リスト形式） -->  
<div id="settingsModal" class="modal hidden">  
  <div class="modal-content">  
    <h3 style="margin-bottom:10px;">アプリ設定</h3>  
    <div class="setup-box">  
      <div style="background:#fffaf5; padding:8px; border-radius:8px; border:1px solid #fde68a; display:flex; justify-content:space-between; align-items:center;">  
        <div style="text-align:left;">  
          <div style="font-size:0.75rem; color:#854d0e;">個別ID（ログイン用）</div>  
          <div id="modalMyIdDisplay" style="font-size:0.9rem; font-weight:bold; color:#443831;"></div>  
        </div>  
        <button type="button" class="copy-btn" onclick="copyToClipboard(document.getElementById('modalMyIdDisplay').innerText)">コピー</button>  
      </div>  
  
      <div class="settings-list">  
        <div class="settings-item" onclick="openSubModal('nameModal')">  
          <span>名前の変更</span>  
          <span>&gt;</span>  
        </div>  
        <div class="settings-item" id="regionMenuRow" onclick="openSubModal('regionModal')">  
          <span>お住まいの地域の変更</span>  
          <span>&gt;</span>  
        </div>  
        <div class="settings-item" onclick="openSubModal('passwordModalSub')">  
          <span>パスワードの変更</span>  
          <span>&gt;</span>  
        </div>  
        <div class="settings-item" onclick="logoutApp()" style="color:#ef4444;">  
          <span>ログアウト</span>  
          <span>&gt;</span>  
        </div>  
        <div class="settings-item" onclick="handleDeleteAccount()" style="color:#ef4444;">  
          <span>アカウントを削除</span>  
          <span>&gt;</span>  
        </div>  
      </div>  
  
      <button type="button" class="settings-icon-btn" style="background:#e2e8f0; width:100%; margin-top:4px; padding:10px;" onclick="closeSettings()">閉じる</button>  
    </div>  
  </div>  
</div>  
  
<!-- サブ画面1：名前変更モーダル -->  
<div id="nameModal" class="modal hidden" style="z-index:45;">  
  <div class="modal-content">  
    <h3 style="margin-bottom:10px; color:#d97706;">名前の変更</h3>  
    <div class="setup-box" style="text-align:left;">  
      <label>新しい名前</label>  
      <input type="text" id="subNameInput" placeholder="名前を入力">  
      <div style="display:flex; gap:8px; margin-top:12px;">  
        <button type="button" class="btn-main" style="flex:1; padding:10px;" onclick="saveSubName()">保存する</button>  
        <button type="button" class="settings-icon-btn" style="flex:1; background:#e2e8f0; padding:10px;" onclick="closeSubModal('nameModal')">キャンセル</button>  
      </div>  
    </div>  
  </div>  
</div>  
  
<!-- サブ画面2：地域変更モーダル -->  
<div id="regionModal" class="modal hidden" style="z-index:45;">  
  <div class="modal-content">  
    <h3 style="margin-bottom:10px; color:#d97706;">お住まいの地域の変更</h3>  
    <div class="setup-box" style="text-align:left;">  
      <label>お住まいの地域</label>  
      <div style="display:flex; gap:6px;">  
        <input type="text" id="subRegionInput" placeholder="例: 東京都新宿区">  
        <button type="button" class="settings-icon-btn" onclick="fetchCurrentLocation('subRegionInput')">現在地から取得</button>  
      </div>  
      <div style="display:flex; gap:8px; margin-top:12px;">  
        <button type="button" class="btn-main" style="flex:1; padding:10px;" onclick="saveSubRegion()">保存する</button>  
        <button type="button" class="settings-icon-btn" style="flex:1; background:#e2e8f0; padding:10px;" onclick="closeSubModal('regionModal')">キャンセル</button>  
      </div>  
    </div>  
  </div>  
</div>  
  
<!-- サブ画面3：パスワード変更モーダル -->  
<div id="passwordModalSub" class="modal hidden" style="z-index:45;">  
  <div class="modal-content">  
    <h3 style="margin-bottom:10px; color:#d97706;">パスワードの変更</h3>  
    <div class="setup-box" style="text-align:left;">  
      <label>新しいパスワード</label>  
      <input type="password" id="modalNewPasswordInput" placeholder="新しいパスワードを入力">  
      <div style="display:flex; gap:8px; margin-top:12px;">  
        <button type="button" class="btn-main" style="flex:1; padding:10px;" onclick="saveNewPassword()">変更する</button>  
        <button type="button" class="settings-icon-btn" style="flex:1; background:#e2e8f0; padding:10px;" onclick="closeSubModal('passwordModalSub')">キャンセル</button>  
      </div>  
    </div>  
  </div>  
</div>  
  
<script>  
  // ※GASのウェブアプリURLをここに設定してください（例: "https://script.google.com/macros/s/..."）  
  var CONFIG_MANUAL_APP_URL = "[https://script.google.com/macros/s/AKfycbw5O9Yhbq4NbFAT9uwNsaRBhR-iKz8YfSZZIGD_CGzG0SDG7zL_3-X1QVJdL75wd6y9Bg/exec](https://script.google.com/macros/s/AKfycbw5O9Yhbq4NbFAT9uwNsaRBhR-iKz8YfSZZIGD_CGzG0SDG7zL_3-X1QVJdL75wd6y9Bg/exec)";   
  
  var globalMyId = '';  
  var globalMyName = '';  
  var globalMyRole = 'child';  
  var globalGroupId = '';  
  var globalMyRegion = '未設定';  
  var pollInterval = null;  
  var isShindoiModalOpen = false;  
  var appBaseUrl = '';  
  
  var qrStream = null;  
  var qrTargetInputId = null;  
  var qrScanningActive = false;  
  
  var PREF_CODE_MAP = {  
    "01":"北海道","02":"青森県","03":"岩手県","04":"宮城県","05":"秋田県","06":"山形県","07":"福島県",  
    "08":"茨城県","09":"栃木県","10":"群馬県","11":"埼玉県","12":"千葉県","13":"東京都","14":"神奈川県",  
    "15":"新潟県","16":"富山県","17":"石川県","18":"福井県","19":"山梨県","20":"長野県","21":"岐阜県",  
    "22":"静岡県","23":"愛知県","24":"三重県","25":"滋賀県","26":"京都府","27":"大阪府","28":"兵庫県",  
    "29":"奈良県","30":"和歌山県","31":"鳥取県","32":"島根県","33":"岡山県","34":"広島県","35":"山口県",  
    "36":"徳島県","37":"香川県","38":"愛媛県","39":"高知県","40":"福岡県","41":"佐賀県","42":"長崎県",  
    "43":"熊本県","44":"大分県","45":"宮崎県","46":"鹿児島県","47":"沖縄県"  
  };  
  
  var parentQuestionList = [  
    "いま何してる？",  
    "ご飯食べた？",  
    "体調どう？",  
    "連絡してね"  
  ];  
  
  var answerMap = {  
    "いま何してる？": ["勉強中・大学だよ", "バイト・仕事中だよ", "友達と出かけているよ", "家でゆっくりしてるよ", "寝ていたよ"],  
    "ご飯食べた？": ["食べたよ！自炊した", "外食・買ったもの食べたよ", "これから食べるよ", "まだ食べてないよ"],  
    "体調どう？": ["元気いっぱいだよ！", "少し疲れたよ", "風邪気味・だるいかも", "大丈夫だよ"],  
    "連絡してね": ["了解！", "あとで電話・連絡するね", "いま手が離せないよ", "わかった！"]  
  };  
  
  function safeGet(key, fallback) {  
    try { return window.localStorage.getItem(key) || fallback; } catch (e) { return fallback; }  
  }  
  function safeSet(key, val) {  
    try { window.localStorage.setItem(key, val); } catch (e) {}  
  }  
  function safeDel(key) {  
    try { window.localStorage.removeItem(key); } catch (e) {}  
  }  
  
  function extractGroupParamFromString(str) {  
    if (!str) return '';  
    var match = str.match(/[?&#]group=([A-Za-z0-9_-]+)/);  
    return match ? match[1] : '';  
  }  
  
  function bootApp(inviteGroupId) {  
    var cleanInvite = (inviteGroupId || '').trim().toUpperCase();  
    if (cleanInvite) {  
      safeSet('bridge_invite_groupId', cleanInvite);  
    }  
  
    globalMyId = safeGet('bridge_v13_myId', '');  
    globalMyName = safeGet('bridge_v13_name', '');  
    globalMyRole = safeGet('bridge_v13_role', 'child');  
    globalGroupId = safeGet('bridge_v13_groupId', '');  
    globalMyRegion = safeGet('bridge_v13_region', '未設定');  
  
    if (globalMyId && globalGroupId) {  
      startApp();  
    } else if (globalMyId && !globalGroupId) {  
      showRejoinGroupScreen();  
    } else {  
      showSetupScreen(Boolean(cleanInvite));  
    }  
  }  
  
  function initAppWithLocation() {  
    var didBoot = false;  
    var safeBootOnce = function(grp) {  
      if (didBoot) return;  
      didBoot = true;  
      bootApp(grp);  
    };  
  
    setTimeout(function() {  
      var fallbackGrp = '';  
      try { fallbackGrp = extractGroupParamFromString(window.location.href); } catch (e) {}  
      if (!fallbackGrp) {  
        try { fallbackGrp = extractGroupParamFromString(document.referrer); } catch (e) {}  
      }  
      safeBootOnce(fallbackGrp);  
    }, 800);  
  
    var grp = '';  
    try { grp = extractGroupParamFromString(window.location.href); } catch (e) {}  
    safeBootOnce(grp);  
  }  
  
  window.addEventListener('DOMContentLoaded', initAppWithLocation);  
  
  // ==========================================  
  // GitHub Pages用：カメラ自動読み取り（リアルタイムスキャン）  
  // ==========================================  
  function openQrScanner(targetInputId) {  
    qrTargetInputId = targetInputId;  
    var modal = document.getElementById('qrScannerModal');  
    var statusEl = document.getElementById('qrScanStatus');  
    var videoEl = document.getElementById('qrVideo');  
      
    modal.classList.remove('hidden');  
    statusEl.innerText = 'カメラを起動しています...';  
    qrScanningActive = true;  
  
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {  
      statusEl.innerText = 'お使いのブラウザはカメラに対応していません';  
      return;  
    }  
  
    navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } })  
      .then(function(stream) {  
        qrStream = stream;  
        videoEl.srcObject = stream;  
        videoEl.setAttribute('playsinline', true);  
        videoEl.play();  
        statusEl.innerText = 'QRコードを枠内に映してください';  
        requestAnimationFrame(tickQrScan);  
      })  
      .catch(function(err) {  
        navigator.mediaDevices.getUserMedia({ video: true })  
          .then(function(stream) {  
            qrStream = stream;  
            videoEl.srcObject = stream;  
            videoEl.setAttribute('playsinline', true);  
            videoEl.play();  
            statusEl.innerText = 'QRコードを枠内に映してください';  
            requestAnimationFrame(tickQrScan);  
          })  
          .catch(function(e) {  
            statusEl.innerText = 'カメラの起動がブロックされました。ブラウザの設定をご確認ください。';  
          });  
      });  
  }  
  
  function closeQrScanner() {  
    qrScanningActive = false;  
    if (qrStream) {  
      qrStream.getTracks().forEach(function(track) { track.stop(); });  
      qrStream = null;  
    }  
    var videoEl = document.getElementById('qrVideo');  
    if (videoEl) {  
      videoEl.srcObject = null;  
    }  
    document.getElementById('qrScannerModal').classList.add('hidden');  
  }  
  
  function tickQrScan() {  
    if (!qrScanningActive) return;  
    var videoEl = document.getElementById('qrVideo');  
    var canvasEl = document.getElementById('qrCanvas');  
      
    if (videoEl && videoEl.readyState === videoEl.HAVE_ENOUGH_DATA && typeof jsQR !== 'undefined') {  
      try {  
        canvasEl.height = videoEl.videoHeight;  
        canvasEl.width = videoEl.videoWidth;  
        var ctx = canvasEl.getContext('2d');  
        ctx.drawImage(videoEl, 0, 0, canvasEl.width, canvasEl.height);  
        var imageData = ctx.getImageData(0, 0, canvasEl.width, canvasEl.height);  
        var code = jsQR(imageData.data, imageData.width, imageData.height, { inversionAttempts: 'dontInvert' });  
        if (code && code.data) {  
          applyScannedQrData(code.data);  
          return;  
        }  
      } catch (e) {}  
    }  
    if (qrScanningActive) {  
      requestAnimationFrame(tickQrScan);  
    }  
  }  
  
  function applyScannedQrData(rawText) {  
    var extractedGrp = extractGroupParamFromString(rawText);  
    if (!extractedGrp) {  
      extractedGrp = rawText.trim().toUpperCase();  
    }  
    if (extractedGrp) {  
      var inputEl = document.getElementById(qrTargetInputId);  
      if (inputEl) {  
        inputEl.value = extractedGrp;  
      }  
      closeQrScanner();  
      alert('QRコードを自動読み取りしました！\nグループID: ' + extractedGrp);  
    }  
  }  
  
  // ==========================================  
  // API通信ラッパー（GitHub PagesからGASへ接続）  
  // ==========================================  
  function callGasApi(methodName, args, successCallback, failureCallback) {  
    var appUrl = CONFIG_MANUAL_APP_URL;  
    if (!appUrl) {  
      alert('設定エラー: CONFIG_MANUAL_APP_URL にGASのウェブアプリURLを設定してください。');  
      if (failureCallback) failureCallback(new Error('URL未設定'));  
      return;  
    }  
  
    var payload = {  
      method: methodName,  
      args: args  
    };  
  
    fetch(appUrl, {  
      method: 'POST',  
      body: JSON.stringify(payload)  
    })  
    .then(function(res) { return res.json(); })  
    .then(function(res) {  
      if (res.status === 'success') {  
        if (successCallback) successCallback(res.data);  
      } else {  
        if (failureCallback) failureCallback(new Error(res.message || '不明なエラー'));  
        else alert('エラー: ' + (res.message || '不明なエラー'));  
      }  
    })  
    .catch(function(err) {  
      if (failureCallback) failureCallback(err);  
      else alert('通信エラー: ' + err.message);  
    });  
  }  
  
  // ==========================================  
  // QRコード生成・表示機能  
  // ==========================================  
  function getEffectiveAppUrl() {  
    if (CONFIG_MANUAL_APP_URL) {  
      return CONFIG_MANUAL_APP_URL.split('?')[0].split('#')[0];  
    }  
    return window.location.href.split('?')[0].split('#')[0];  
  }  
  
  function openQrDisplayModal() {  
    var targetGroupId = globalGroupId || document.getElementById('groupModalIdDisplay').innerText.trim();  
    if (!targetGroupId) {  
      alert('グループIDが取得できませんでした');  
      return;  
    }  
  
    var baseUrl = getEffectiveAppUrl();  
    var qrContent = baseUrl ? (baseUrl + '?group=' + targetGroupId) : targetGroupId;  
  
    var imgEl = document.getElementById('qrDisplayImage');  
    var textEl = document.getElementById('qrModalGroupIdText');  
    var modalEl = document.getElementById('qrDisplayModal');  
  
    imgEl.src = 'https://api.qrserver.com/v1/create-qr-code/?size=250x250&margin=10&data=' + encodeURIComponent(qrContent);  
    textEl.innerText = 'グループID: ' + targetGroupId;  
    modalEl.classList.remove('hidden');  
  }  
  
  function closeQrDisplayModal() {  
    document.getElementById('qrDisplayModal').classList.add('hidden');  
  }  
  
  function copyToClipboard(text) {  
    if (navigator.clipboard && navigator.clipboard.writeText) {  
      navigator.clipboard.writeText(text).then(function() {  
        alert('コピーしました: ' + text);  
      }).catch(function() {  
        fallbackCopy(text);  
      });  
    } else {  
      fallbackCopy(text);  
    }  
  }  
  
  function fallbackCopy(text) {  
    var temp = document.createElement('textarea');  
    temp.value = text;  
    document.body.appendChild(temp);  
    temp.select();  
    try {  
      document.execCommand('copy');  
      alert('コピーしました: ' + text);  
    } catch (e) {  
      alert('ID: ' + text);  
    }  
    document.body.removeChild(temp);  
  }  
  
  function switchView(target) {  
    var loginBox = document.getElementById('loginFormBox');  
    var registerBox = document.getElementById('registerFormBox');  
    var rejoinBox = document.getElementById('rejoinGroupBox');  
      
    if (loginBox) loginBox.classList.add('hidden');  
    if (registerBox) registerBox.classList.add('hidden');  
    if (rejoinBox) rejoinBox.classList.add('hidden');  
  
    if (target === 'login' && loginBox) {  
      loginBox.classList.remove('hidden');  
    } else if (target === 'register' && registerBox) {  
      registerBox.classList.remove('hidden');  
    } else if (target === 'rejoin' && rejoinBox) {  
      rejoinBox.classList.remove('hidden');  
    }  
  }  
  
  function showSetupScreen(openRegisterDirect) {  
    if (pollInterval) clearInterval(pollInterval);  
    document.body.classList.remove('theme-parent');  
    hideAllMainAndModals();  
  
    document.getElementById('initName').value = '';  
    document.getElementById('initPassword').value = '';  
    document.getElementById('initRegion').value = '';  
    document.getElementById('loginIdOrName').value = '';  
    document.getElementById('loginPassword').value = '';  
      
    var pendingInvite = safeGet('bridge_invite_groupId', '');  
    if (pendingInvite) {  
      document.getElementById('initGroupMode').value = 'join';  
      document.getElementById('initGroupId').value = pendingInvite;  
      switchView('register');  
    } else {  
      document.getElementById('initGroupMode').value = 'create';  
      document.getElementById('initGroupId').value = '';  
      switchView(openRegisterDirect ? 'register' : 'login');  
    }  
  
    toggleRoleSetupUI();  
    toggleGroupModeInput();  
  
    var setupEl = document.getElementById('setupScreen');  
    setupEl.classList.remove('hidden');  
    setupEl.style.display = 'flex';  
  }  
  
  function showRejoinGroupScreen() {  
    if (pollInterval) clearInterval(pollInterval);  
    document.body.classList.remove('theme-parent');  
    hideAllMainAndModals();  
  
    document.getElementById('rejoinUserNameDisplay').innerText = globalMyName;  
    document.getElementById('rejoinUserIdDisplay').innerText = globalMyId;  
      
    var pendingInvite = safeGet('bridge_invite_groupId', '');  
    if (pendingInvite) {  
      document.getElementById('rejoinGroupMode').value = 'join';  
      document.getElementById('rejoinGroupIdInput').value = pendingInvite;  
    } else {  
      document.getElementById('rejoinGroupMode').value = 'create';  
      document.getElementById('rejoinGroupIdInput').value = '';  
    }  
    toggleRejoinGroupModeInput();  
  
    switchView('rejoin');  
    var setupEl = document.getElementById('setupScreen');  
    setupEl.classList.remove('hidden');  
    setupEl.style.display = 'flex';  
  }  
  
  function hideAllMainAndModals() {  
    var ids = ['mainScreen', 'childUI', 'parentUI', 'dailyHealthModal', 'shindoiModal', 'settingsModal', 'groupModal', 'parentMessageModal', 'nameModal', 'regionModal', 'passwordModalSub', 'tutorialModal', 'qrScannerModal', 'qrDisplayModal'];  
    for (var i = 0; i < ids.length; i++) {  
      var el = document.getElementById(ids[i]);  
      if (el) el.classList.add('hidden');  
    }  
  }  
  
  function toggleRoleSetupUI() {  
    var role = document.getElementById('initRole').value;  
    var regionBox = document.getElementById('regionSetupBox');  
    if (role === 'parent') {  
      regionBox.classList.add('hidden');  
    } else {  
      regionBox.classList.remove('hidden');  
    }  
  }  
  
  function toggleGroupModeInput() {  
    var mode = document.getElementById('initGroupMode').value;  
    var joinBox = document.getElementById('joinIdBox');  
    if (mode === 'join') {  
      joinBox.classList.remove('hidden');  
    } else {  
      joinBox.classList.add('hidden');  
    }  
  }  
  
  function toggleRejoinGroupModeInput() {  
    var mode = document.getElementById('rejoinGroupMode').value;  
    var joinBox = document.getElementById('rejoinJoinIdBox');  
    if (mode === 'join') {  
      joinBox.classList.remove('hidden');  
    } else {  
      joinBox.classList.add('hidden');  
    }  
  }  
  
  function submitRejoinGroup() {  
    var mode = document.getElementById('rejoinGroupMode').value;  
    var inputGroupId = document.getElementById('rejoinGroupIdInput').value.trim().toUpperCase();  
  
    if (mode === 'join' && !inputGroupId) {  
      alert('参加するグループIDを入力してください');  
      return;  
    }  
  
    if (mode === 'create') {  
      callGasApi('createGroupForExistingUser', [globalMyId], function(res) {  
        globalGroupId = res.groupId;  
        safeSet('bridge_v13_groupId', globalGroupId);  
        safeDel('bridge_invite_groupId');  
        alert('新しいグループを作成しました！\nグループID: ' + res.groupId);  
        startAppWithTutorial();  
      });  
    } else {  
      callGasApi('joinGroupForExistingUser', [globalMyId, inputGroupId], function(res) {  
        globalGroupId = res.groupId;  
        safeSet('bridge_v13_groupId', globalGroupId);  
        safeDel('bridge_invite_groupId');  
        alert('グループに参加しました！');  
        startAppWithTutorial();  
      });  
    }  
  }  
  
  function fetchCurrentLocation(targetInputId) {  
    var inputEl = document.getElementById(targetInputId);  
    if (!inputEl) return;  
  
    if (navigator.geolocation) {  
      inputEl.value = '位置情報を取得中...';  
      navigator.geolocation.getCurrentPosition(  
        function(pos) {  
          var lat = pos.coords.latitude;  
          var lon = pos.coords.longitude;  
          var gsiUrl = '[https://mreversegeocoder.gsi.go.jp/reverse-geocoder/LonLatToAddress?lat=' + lat + '&lon=](https://mreversegeocoder.gsi.go.jp/reverse-geocoder/LonLatToAddress?lat='%20+%20lat%20+%20'&lon=)' + lon;  
            
          fetch(gsiUrl)  
            .then(function(res) { return res.json(); })  
            .then(function(data) {  
              if (data && data.results && data.results.muniCd) {  
                var muniCd = String(data.results.muniCd).padStart(5, '0');  
                var prefCode = muniCd.substring(0, 2);  
                var prefName = PREF_CODE_MAP[prefCode] || '';  
                var muniName = (data.results.lv01Nm || '').split('　')[0];  
                if (prefName && muniName) {  
                  inputEl.value = prefName + muniName;  
                  return;  
                }  
              }  
              inputEl.value = '東京都新宿区';  
            })  
            .catch(function() { inputEl.value = '東京都新宿区'; });  
        },  
        function() {  
          alert('位置情報の取得に失敗しました。直接入力してください。');  
          inputEl.value = '';  
        },  
        { timeout: 10000 }  
      );  
    } else {  
      alert('お使いのブラウザは位置情報に対応していません');  
    }  
  }  
  
  function registerUser() {  
    var nameInput = document.getElementById('initName').value.trim();  
    var passInput = document.getElementById('initPassword').value.trim();  
    var roleInput = document.getElementById('initRole').value;  
    var mode = document.getElementById('initGroupMode').value;  
    var regionInput = roleInput === 'parent' ? '自動連動' : (document.getElementById('initRegion').value.trim() || '東京都新宿区');  
    var inputGroupId = document.getElementById('initGroupId').value.trim().toUpperCase();  
  
    if (!nameInput || !passInput) {  
      alert('名前とパスワードを入力してください');  
      return;  
    }  
    if (mode === 'join' && !inputGroupId) {  
      alert('参加するグループIDを入力してください');  
      return;  
    }  
  
    var regBtn = document.getElementById('registerBtn');  
    if (regBtn) {  
      regBtn.disabled = true;  
      regBtn.innerText = '登録中...';  
    }  
  
    var resetBtn = function() {  
      if (regBtn) {  
        regBtn.disabled = false;  
        regBtn.innerText = '新規登録してはじめる';  
      }  
    };  
  
    if (mode === 'create') {  
      callGasApi('createGroup', [nameInput, passInput, roleInput, regionInput], function(res) {  
        resetBtn();  
        safeDel('bridge_invite_groupId');  
        saveLocalAndStart(res, true);  
      }, function(err) {  
        resetBtn();  
        alert('登録エラー: ' + err.message);  
      });  
    } else {  
      callGasApi('joinGroup', [nameInput, passInput, roleInput, inputGroupId, regionInput], function(res) {  
        resetBtn();  
        safeDel('bridge_invite_groupId');  
        saveLocalAndStart(res, true);  
      }, function(err) {  
        resetBtn();  
        alert('参加エラー: ' + err.message);  
      });  
    }  
  }  
  
  function handleLogin() {  
    var idOrName = document.getElementById('loginIdOrName').value.trim();  
    var password = document.getElementById('loginPassword').value.trim();  
  
    if (!idOrName || !password) {  
      alert('個別ID または 名前 とパスワードを入力してください');  
      return;  
    }  
  
    var loginBtn = document.getElementById('loginBtn');  
    if (loginBtn) {  
      loginBtn.disabled = true;  
      loginBtn.innerText = 'ログイン中...';  
    }  
  
    callGasApi('loginUser', [idOrName, password], function(res) {  
      if (loginBtn) {  
        loginBtn.disabled = false;  
        loginBtn.innerText = 'ログインする';  
      }  
      if (res.success) {  
        saveLocalAndStart(res.user, false);  
        alert('ログインしました！おかえりなさい、' + res.user.name + 'さん');  
      } else {  
        alert(res.message);  
      }  
    }, function(err) {  
      if (loginBtn) {  
        loginBtn.disabled = false;  
        loginBtn.innerText = 'ログインする';  
      }  
      alert('ログインエラー: ' + err.message);  
    });  
  }  
  
  function saveLocalAndStart(res, isFirstTime) {  
    globalMyId = res.myId;  
    globalMyName = res.name;  
    globalMyRole = res.role;  
    globalGroupId = res.groupId || '';  
    globalMyRegion = res.region;  
  
    safeSet('bridge_v13_myId', globalMyId);  
    safeSet('bridge_v13_name', globalMyName);  
    safeSet('bridge_v13_role', globalMyRole);  
    safeSet('bridge_v13_groupId', globalGroupId);  
    safeSet('bridge_v13_region', globalMyRegion);  
  
    if (globalGroupId) {  
      if (isFirstTime) {  
        startAppWithTutorial();  
      } else {  
        startApp();  
      }  
    } else {  
      showRejoinGroupScreen();  
    }  
  }  
  
  function startAppWithTutorial() {  
    startApp();  
    document.getElementById('tutorialModal').classList.remove('hidden');  
  }  
  
  function closeTutorialModal() {  
    document.getElementById('tutorialModal').classList.add('hidden');  
  }  
  
  function startApp() {  
    document.getElementById('setupScreen').classList.add('hidden');  
    document.getElementById('setupScreen').style.display = 'none';  
    document.getElementById('mainScreen').classList.remove('hidden');  
  
    document.getElementById('userNameDisplay').innerText = globalMyName;  
  
    if (globalMyRole === 'parent') {  
      document.body.classList.add('theme-parent');  
      document.getElementById('parentUI').classList.remove('hidden');  
      document.getElementById('childUI').classList.add('hidden');  
    } else {  
      document.body.classList.remove('theme-parent');  
      document.getElementById('childUI').classList.remove('hidden');  
      document.getElementById('parentUI').classList.add('hidden');  
    }  
  
    syncDataAndUI();  
    if (pollInterval) clearInterval(pollInterval);  
    pollInterval = setInterval(syncDataAndUI, 6000);  
  }  
  
  function logoutApp() {  
    if (!confirm('ログアウトしますか？')) return;  
    clearLocalAndShowSetup();  
  }  
  
  function handleLeaveGroup() {  
    if (!confirm('グループを脱退しますか？（アカウント情報はそのまま残ります）')) return;  
    callGasApi('leaveGroupOnly', [globalMyId], function() {  
      globalGroupId = '';  
      safeSet('bridge_v13_groupId', '');  
      alert('グループを脱退しました。新しいグループを作成または参加してください。');  
      showRejoinGroupScreen();  
    });  
  }  
  
  function handleDeleteAccount() {  
    if (!confirm('本当にアカウントを完全に削除しますか？（この操作は取り消せません）')) return;  
    callGasApi('deleteAccount', [globalMyId], function() {  
      alert('アカウントを削除しました');  
      clearLocalAndShowSetup();  
    });  
  }  
  
  function clearLocalAndShowSetup() {  
    safeDel('bridge_v13_myId');  
    safeDel('bridge_v13_name');  
    safeDel('bridge_v13_role');  
    safeDel('bridge_v13_groupId');  
    safeDel('bridge_v13_region');  
    globalMyId = '';  
    globalMyName = '';  
    globalGroupId = '';  
    showSetupScreen(false);  
  }  
  
  function setLineInviteLink(baseUrl) {  
    var cleanUrl = getEffectiveAppUrl();  
    var shareUrl = cleanUrl ? (cleanUrl + '?group=' + globalGroupId) : '';  
    var inviteMsg = '【おやこ Bridgeへ招待】\n家族の連絡用アプリに参加してね！\n';  
    if (shareUrl) {  
      inviteMsg += shareUrl;  
    }  
  
    var lineBtn = document.getElementById('lineInviteBtn');  
    if (lineBtn) {  
      lineBtn.href = 'https://line.me/R/msg/text/?' + encodeURIComponent(inviteMsg);  
    }  
  }  
  
  function openGroupModal() {  
    document.getElementById('groupModal').classList.remove('hidden');  
    document.getElementById('groupModalIdDisplay').innerText = globalGroupId;  
      
    setLineInviteLink(appBaseUrl);  
  
    var container = document.getElementById('membersListContainer');  
    container.innerHTML = '読み込み中...';  
  
    callGasApi('getGroupInfo', [globalGroupId], function(info) {  
      if (info.appUrl) {  
        appBaseUrl = info.appUrl;  
        setLineInviteLink(appBaseUrl);  
      }  
      document.getElementById('groupModalNameInput').value = info.groupName || 'マイグループ';  
      document.getElementById('headerGroupNameDisplay').innerText = info.groupName || 'マイグループ';  
      var members = info.members || [];  
      if (members.length === 0) {  
        container.innerHTML = 'メンバーがいません';  
        return;  
      }  
      var html = '';  
      for (var i = 0; i < members.length; i++) {  
        var m = members[i];  
        var roleStr = m.role === 'child' ? '子' : '親';  
        html += '<div style="margin-bottom:6px; border-bottom:1px solid #f3e5d8; padding-bottom:4px;">' +  
          '<strong>' + m.name + '</strong> (' + roleStr + ') <span style="font-size:0.75rem; color:#854d0e;">[' + m.myId + ']</span><br>' +  
          '<small style="color:#d97706;">地域: ' + m.region + '</small>' +  
        '</div>';  
      }  
      container.innerHTML = html;  
    });  
  }  
  
  function closeGroupModal() {  
    document.getElementById('groupModal').classList.add('hidden');  
  }  
  
  function saveGroupName() {  
    var newName = document.getElementById('groupModalNameInput').value.trim();  
    if (!newName) {  
      alert('グループ名を入力してください');  
      return;  
    }  
    callGasApi('updateGroupName', [globalGroupId, newName], function() {  
      alert('グループ名を保存しました');  
      document.getElementById('headerGroupNameDisplay').innerText = newName;  
    });  
  }  
  
  function getTodayHealthKey() {  
    var today = new Date();  
    return 'bridge_health_done_' + today.getFullYear() + '_' + (today.getMonth()+1) + '_' + today.getDate() + '_' + globalMyId;  
  }  
  
  function checkDailyHealthStatus(members) {  
    if (globalMyRole !== 'child' || !globalGroupId) return;  
    if (isShindoiModalOpen) return;  
  
    var isLinkedWithOthers = members && members.length >= 2;  
    if (!isLinkedWithOthers) return;  
  
    if (!safeGet(getTodayHealthKey(), '')) {  
      document.getElementById('dailyHealthModal').classList.remove('hidden');  
    }  
  }  
  
  function submitDailyHealth(content) {  
    safeSet(getTodayHealthKey(), 'true');  
    document.getElementById('dailyHealthModal').classList.add('hidden');  
  
    callGasApi('saveData', [globalGroupId, globalMyId, 'ALL', globalMyName, globalMyRole, '体調報告', content], function() {  
      alert('本日の健康報告を送信しました');  
      syncDataAndUI();  
    });  
  }  
  
  function openShindoiModalFromPopup() {  
    isShindoiModalOpen = true;  
    document.getElementById('dailyHealthModal').classList.add('hidden');  
    document.getElementById('shindoiModal').classList.remove('hidden');  
  }  
  
  function cancelShindoiToHealthPopup() {  
    isShindoiModalOpen = false;  
    document.getElementById('shindoiModal').classList.add('hidden');  
    document.getElementById('dailyHealthModal').classList.remove('hidden');  
  }  
  
  function submitShindoi() {  
    var checkboxes = document.querySelectorAll('input[name="shindoiReason"]:checked');  
    var reasons = [];  
    for (var i = 0; i < checkboxes.length; i++) reasons.push(checkboxes[i].value);  
  
    var freeText = document.getElementById('shindoiFreeText').value.trim();  
    var content = 'しんどい';  
    if (reasons.length > 0) content += ' (' + reasons.join(', ') + ')';  
    if (freeText) content += ' - ' + freeText;  
  
    safeSet(getTodayHealthKey(), 'true');  
    isShindoiModalOpen = false;  
    document.getElementById('shindoiModal').classList.add('hidden');  
  
    callGasApi('saveData', [globalGroupId, globalMyId, 'ALL', globalMyName, globalMyRole, '体調報告', content], function() {  
      alert('健康報告を送信しました');  
      syncDataAndUI();  
    });  
  }  
  
  function triggerDisasterSimulation() {  
    if (globalMyRole === 'child') {  
      document.getElementById('disasterCheckModal').classList.remove('hidden');  
    } else {  
      alert('親側画面です。子側で安否確認テストを行ってください。');  
    }  
  }  
  
  function submitAnpi(status) {  
    document.getElementById('disasterCheckModal').classList.add('hidden');  
    callGasApi('saveData', [globalGroupId, globalMyId, 'ALL', globalMyName, globalMyRole, '安否確認', '無事です'], function() {  
      alert('安否情報を送信しました');  
      syncDataAndUI();  
    });  
  }  
  
  function openDisasterDetailsModal() {  
    document.getElementById('disasterCheckModal').classList.add('hidden');  
    document.getElementById('disasterDetailsModal').classList.remove('hidden');  
  }  
  
  function closeAllModals() {  
    document.getElementById('disasterDetailsModal').classList.add('hidden');  
  }  
  
  function submitAnpiDetail() {  
    var checkboxes = document.querySelectorAll('input[name="anpiReason"]:checked');  
    var reasons = [];  
    for (var i = 0; i < checkboxes.length; i++) reasons.push(checkboxes[i].value);  
    var freeText = document.getElementById('anpiFreeText').value.trim();  
    var sendLoc = document.getElementById('sendLocationCheck').checked;  
  
    var content = '被害あり';  
    if (reasons.length > 0) content += ' (' + reasons.join(', ') + ')';  
    if (freeText) content += ' - ' + freeText;  
  
    if (sendLoc && navigator.geolocation) {  
      navigator.geolocation.getCurrentPosition(function(pos) {  
        var mapUrl = 'https://maps.google.com/?q=' + pos.coords.latitude + ',' + pos.coords.longitude;  
        content += '<br>位置情報: <a href="' + mapUrl + '" target="_blank">Googleマップで開く</a>';  
        sendAnpiDataFinal(content);  
      }, function() {  
        sendAnpiDataFinal(content + ' (位置情報取得失敗)');  
      });  
    } else {  
      sendAnpiDataFinal(content);  
    }  
  }  
  
  function sendAnpiDataFinal(content) {  
    closeAllModals();  
    callGasApi('saveData', [globalGroupId, globalMyId, 'ALL', globalMyName, globalMyRole, '緊急安否', content], function() {  
      alert('被災状況を送信しました');  
      syncDataAndUI();  
    });  
  }  
  
  function openParentMessageModal() {  
    document.getElementById('parentMessageModal').classList.remove('hidden');  
  }  
  
  function closeParentMessageModal() {  
    document.getElementById('parentMessageModal').classList.add('hidden');  
  }  
  
  function sendParentQuestion(questionText) {  
    var targetSelect = document.getElementById('parentTargetChildSelect');  
    var toId = targetSelect ? targetSelect.value : 'ALL';  
  
    callGasApi('saveData', [globalGroupId, globalMyId, toId, globalMyName, globalMyRole, 'メッセージ質問', questionText], function() {  
      alert('質問を送信しました');  
      closeParentMessageModal();  
      syncDataAndUI();  
    });  
  }  
  
  function sendChildAnswer(questionText, answerText) {  
    callGasApi('saveData', [globalGroupId, globalMyId, 'ALL', globalMyName, globalMyRole, 'メッセージ返信', answerText + ' (「' + questionText + '」への返信)'], function() {  
      alert('返信を送信しました');  
      syncDataAndUI();  
    });  
  }  
  
  function triggerCamera() {  
    document.getElementById('directCameraInput').click();  
  }  
  
  function handleDirectPhoto(input) {  
    if (input.files.length === 0) return;  
    var file = input.files[0];  
    var reader = new FileReader();  
    reader.onload = function(e) {  
      var base64Image = '<img src="' + e.target.result + '" style="max-width:100%; border-radius:0px; margin-top:4px;">';  
      callGasApi('saveData', [globalGroupId, globalMyId, 'ALL', globalMyName, globalMyRole, '写真報告', base64Image], function() {  
        alert('写真を送信しました');  
        input.value = '';  
        syncDataAndUI();  
      });  
    };  
    reader.readAsDataURL(file);  
  }  
  
  function sendSOSWithLocation() {  
    if (!confirm('緊急SOSを送信しますか？ 現在地が一緒に送信されます。')) return;  
    if (navigator.geolocation) {  
      navigator.geolocation.getCurrentPosition(  
        function(position) {  
          var lat = position.coords.latitude;  
          var lng = position.coords.longitude;  
          var mapUrl = 'https://maps.google.com/?q=' + lat + ',' + lng;  
          var content = '緊急事態です！すぐに確認してください。<br>位置情報: <a href="' + mapUrl + '" target="_blank">Googleマップで開く</a>';  
          sendSOSData(content);  
        },  
        function() { sendSOSData('緊急事態です！'); }  
      );  
    } else {  
      sendSOSData('緊急事態です！');  
    }  
  }  
  
  function sendSOSData(content) {  
    callGasApi('saveData', [globalGroupId, globalMyId, 'ALL', globalMyName, globalMyRole, '緊急SOS', content], function() {  
      alert('緊急SOSと位置情報を送信しました');  
      syncDataAndUI();  
    });  
  }  
  
  function openPhotoZoomBySrc(imgSrc, sender, timestamp) {  
    var container = document.getElementById('zoomPhotoContainer');  
    container.innerHTML = '';  
    var bigImg = document.createElement('img');  
    bigImg.src = imgSrc;  
    bigImg.style.maxWidth = '100%';  
    bigImg.style.maxHeight = '75vh';  
    bigImg.style.borderRadius = '0px';  
    container.appendChild(bigImg);  
  
    document.getElementById('zoomPhotoMeta').innerText = sender + ' (' + timestamp + ')';  
    document.getElementById('photoZoomModal').classList.remove('hidden');  
  }  
  
  function closePhotoZoomModal() {  
    document.getElementById('photoZoomModal').classList.add('hidden');  
  }  
  
  function openSettings() {  
    document.getElementById('modalMyIdDisplay').innerText = globalMyId;  
    document.getElementById('settingsModal').classList.remove('hidden');  
  }  
    
  function closeSettings() {  
    document.getElementById('settingsModal').classList.add('hidden');  
  }  
  
  function openSubModal(modalId) {  
    closeSettings();  
    if (modalId === 'nameModal') {  
      document.getElementById('subNameInput').value = globalMyName;  
    } else if (modalId === 'regionModal') {  
      document.getElementById('subRegionInput').value = globalMyRegion;  
    } else if (modalId === 'passwordModalSub') {  
      document.getElementById('modalNewPasswordInput').value = '';  
    }  
    document.getElementById(modalId).classList.remove('hidden');  
  }  
  
  function closeSubModal(modalId) {  
    document.getElementById(modalId).classList.add('hidden');  
    openSettings();  
  }  
  
  function saveSubName() {  
    var nameInput = document.getElementById('subNameInput').value.trim();  
    if (!nameInput) {  
      alert('名前を入力してください');  
      return;  
    }  
    globalMyName = nameInput;  
    safeSet('bridge_v13_name', globalMyName);  
  
    callGasApi('updateAccount', [globalMyId, globalMyName, globalMyRegion], function() {  
      alert('名前を変更しました');  
      closeSubModal('nameModal');  
      startApp();  
    });  
  }  
  
  function saveSubRegion() {  
    var regionInput = document.getElementById('subRegionInput').value.trim();  
    globalMyRegion = regionInput;  
    safeSet('bridge_v13_region', globalMyRegion);  
  
    callGasApi('updateAccount', [globalMyId, globalMyName, globalMyRegion], function() {  
      alert('地域を変更しました');  
      closeSubModal('regionModal');  
      startApp();  
    });  
  }  
  
  function saveNewPassword() {  
    var newPass = document.getElementById('modalNewPasswordInput').value.trim();  
    if (!newPass) {  
      alert('新しいパスワードを入力してください');  
      return;  
    }  
    callGasApi('updatePassword', [globalMyId, newPass], function() {  
      alert('パスワードを変更しました');  
      closeSubModal('passwordModalSub');  
    });  
  }  
  
  function syncDataAndUI() {  
    if (!globalGroupId) return;  
    callGasApi('getAppData', [globalGroupId], function(res) {  
      var data = res.logs || [];  
      var members = res.members || [];  
      var groupName = res.groupName || 'マイグループ';  
  
      document.getElementById('headerGroupNameDisplay').innerText = groupName;  
  
      var childMembers = members.filter(function(m) {  
        return m.role === 'child' && m.region && m.region !== '未設定' && m.region !== '自動連動';  
      });  
        
      var regionMenuRow = document.getElementById('regionMenuRow');  
      if (globalMyRole === 'parent') {  
        if (regionMenuRow) regionMenuRow.classList.add('hidden');  
      } else {  
        if (regionMenuRow) regionMenuRow.classList.remove('hidden');  
      }  
  
      var disasterListEl = document.getElementById('disasterInfoList');  
      if (childMembers.length > 0) {  
        var disasterHtml = '';  
        for (var c = 0; c < childMembers.length; c++) {  
          disasterHtml += '<div>・<strong>' + childMembers[c].region + '</strong>（' + childMembers[c].name + '）：発令中の警報・注意報なし / 不審者情報なし</div>';  
        }  
        disasterListEl.innerHTML = disasterHtml;  
      } else {  
        disasterListEl.innerText = '子どもメンバーの地域が登録されるとここに情報が表示されます。';  
      }  
  
      if (globalMyRole === 'parent') {  
        var select = document.getElementById('parentTargetChildSelect');  
        var currentSelected = select ? select.value : 'ALL';  
        if (select) select.innerHTML = '<option value="ALL">すべての子ども</option>';  
        for (var j = 0; j < childMembers.length; j++) {  
          if (select) {  
            var opt = document.createElement('option');  
            opt.value = childMembers[j].myId;  
            opt.innerText = childMembers[j].name + ' (' + childMembers[j].region + ')';  
            select.appendChild(opt);  
          }  
        }  
        if (select) select.value = currentSelected;  
      } else {  
        checkDailyHealthStatus(members);  
      }  
  
      var childContainer = document.getElementById('childLogList');  
      var parentContainer = document.getElementById('parentLogList');  
      var parentHealthReportBox = document.getElementById('parentHealthReportBox');  
      var parentPhotoGridBox = document.getElementById('parentPhotoGridBox');  
        
      var unansweredQueue = [];  
      var todayHealthText = '';  
      var todayHealthColorStyle = 'color: #443831; background: #fff;';  
      var photoItems = [];  
  
      var todayObj = new Date();  
      var todayDatePrefix = (todayObj.getMonth() + 1) + '月' + todayObj.getDate() + '日';  
  
      if (data.length > 0) {  
        if (globalMyRole === 'child') {  
          for (var k = 0; k < data.length; k++) {  
            var seqItem = data[k];  
            var isFromMe = (seqItem.fromId === globalMyId);  
            var isForMe = (seqItem.toId === 'ALL' || seqItem.toId === globalMyId);  
  
            if (!isFromMe && seqItem.type.indexOf('質問') !== -1 && isForMe) {  
              unansweredQueue.push(seqItem.content);  
            } else if (isFromMe && seqItem.type.indexOf('返信') !== -1) {  
              var match = seqItem.content.match(/「(.+?)」への返信/);  
              if (match && match[1]) {  
                var qIdx = unansweredQueue.indexOf(match[1]);  
                if (qIdx !== -1) {  
                  unansweredQueue.splice(qIdx, 1);  
                }  
              }  
            }  
          }  
        }  
  
        var mainHtml = '';  
        for (var i = data.length - 1; i >= 0; i--) {  
          var item = data[i];  
          var isSenderMe = (item.fromId === globalMyId);  
          var isTargetForMe = (item.toId === 'ALL' || item.toId === globalMyId);  
            
          if (globalMyRole === 'child' && !isSenderMe && !isTargetForMe) continue;  
  
          var isSOS = item.type.indexOf('SOS') !== -1 || item.type.indexOf('安否') !== -1;  
          var isPhoto = item.type.indexOf('写真') !== -1;  
          var isHealth = item.type.indexOf('体調') !== -1;  
  
          if (globalMyRole === 'parent' && item.role === 'child' && isHealth && !todayHealthText) {  
            if (item.timestamp.indexOf(todayDatePrefix) !== -1) {  
              todayHealthText = item.sender + ': ' + item.content;  
              if (item.content.indexOf('元気') !== -1) {  
                todayHealthColorStyle = 'color: #15803d; background: #f0fdf4; border: 1.5px solid #22c55e;';  
              } else if (item.content.indexOf('しんどい') !== -1) {  
                todayHealthColorStyle = 'color: #c2410c; background: #fff7ed; border: 1.5px solid #f97316;';  
              }  
            }  
          }  
  
          if (globalMyRole === 'parent' && item.role === 'child' && isPhoto) {  
            var tempDiv = document.createElement('div');  
            tempDiv.innerHTML = item.content;  
            var imgEl = tempDiv.querySelector('img');  
            if (imgEl && imgEl.src) {  
              photoItems.push({  
                src: imgEl.src,  
                sender: item.sender,  
                timestamp: item.timestamp  
              });  
            }  
          }  
  
          var messageClass = isSenderMe ? 'my-message' : 'partner-message';  
          var nameLabel = isSenderMe ? item.sender + ' (自分)' : item.sender + ' (' + (item.role === 'child' ? '子' : '親') + ')';  
          var tagClass = isSenderMe ? 'tag-me' : 'tag-partner';  
          var flexDir = isSenderMe ? 'flex-direction:row-reverse;' : '';  
          var textAlign = isSenderMe ? 'text-align:right;' : 'text-align:left;';  
  
          mainHtml += '<div class="log-card ' + messageClass + ' ' + (isSOS ? 'sos' : '') + ' ' + (isPhoto ? 'photo' : '') + '">' +  
            '<div style="display:flex; justify-content:space-between; margin-bottom:2px; align-items:center; ' + flexDir + '">' +  
              '<span class="tag ' + tagClass + '">' + nameLabel + '</span>' +  
              '<span style="font-size:0.65rem; color:#888;">' + item.timestamp + '</span>' +  
            '</div>' +  
            '<strong>[' + item.type + ']</strong><br>' +  
            '<div style="margin-top:2px; font-size:0.85rem; ' + textAlign + '">' + item.content + '</div>' +  
          '</div>';  
        }  
        childContainer.innerHTML = mainHtml || '<p style="color:#aaa; text-align:center; font-size:0.85rem;">まだ履歴はありません</p>';  
        parentContainer.innerHTML = mainHtml || '<p style="color:#aaa; text-align:center; font-size:0.85rem;">まだ履歴はありません</p>';  
      } else {  
        var emptyHtml = '<p style="color:#aaa; text-align:center; font-size:0.85rem;">まだ履歴はありません</p>';  
        childContainer.innerHTML = emptyHtml;  
        parentContainer.innerHTML = emptyHtml;  
      }  
  
      if (globalMyRole === 'parent') {  
        if (parentHealthReportBox) {  
          parentHealthReportBox.innerText = todayHealthText || 'まだ体調報告がありません';  
          parentHealthReportBox.style = 'padding: 10px; border-radius: 10px; font-size: 0.95rem; font-weight: bold; text-align: center; display: flex; flex-direction: column; justify-content: center; ' + todayHealthColorStyle;  
        }  
        if (parentPhotoGridBox) {  
          parentPhotoGridBox.innerHTML = '';  
          if (photoItems.length === 0) {  
            parentPhotoGridBox.innerHTML = '<span style="grid-column: span 4; color:#888; font-size:0.8rem; text-align:center;">写真はありません</span>';  
          } else {  
            for (var p = 0; p < photoItems.length; p++) {  
              (function(photo) {  
                var img = document.createElement('img');  
                img.src = photo.src;  
                img.className = 'photo-thumb';  
                img.onclick = function() {  
                  openPhotoZoomBySrc(photo.src, photo.sender, photo.timestamp);  
                };  
                parentPhotoGridBox.appendChild(img);  
              })(photoItems[p]);  
            }  
          }  
        }  
      }  
  
      updateMessageUI(unansweredQueue.length > 0 ? unansweredQueue[0] : null);  
    });  
  }  
  
  function updateMessageUI(targetQuestion) {  
    if (globalMyRole === 'parent') {  
      var containerEl = document.getElementById('parentMsgOptionsContainer');  
      if (!containerEl) return;  
      containerEl.innerHTML = '';  
      for (var i = 0; i < parentQuestionList.length; i++) {  
        (function(q) {  
          var btn = document.createElement('button');  
          btn.type = 'button';  
          btn.className = 'btn-msg';  
          btn.innerText = q;  
          btn.onclick = function() { sendParentQuestion(q); };  
          containerEl.appendChild(btn);  
        })(parentQuestionList[i]);  
      }  
    } else {  
      var msgDisplayEl = document.getElementById('childMsgDisplay');  
      var containerEl = document.getElementById('msgOptionsContainer');  
      if (!containerEl || !msgDisplayEl) return;  
      containerEl.innerHTML = '';  
  
      if (targetQuestion && answerMap[targetQuestion]) {  
        msgDisplayEl.innerHTML = '<b>親からの質問:</b> ' + targetQuestion;  
        var ansList = answerMap[targetQuestion];  
        for (var j = 0; j < ansList.length; j++) {  
          (function(ans) {  
            var btn = document.createElement('button');  
            btn.type = 'button';  
            btn.className = 'btn-msg';  
            btn.innerText = ans;  
            btn.onclick = function() { sendChildAnswer(targetQuestion, ans); };  
            containerEl.appendChild(btn);  
          })(ansList[j]);  
        }  
      } else {  
        msgDisplayEl.innerText = 'メッセージはありません';  
      }  
    }  
  }  
</script>  
  
</body>  
</html>  
