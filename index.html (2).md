<!DOCTYPE html>  
<html lang="km">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>KHAV PRoker.kh - Windows ISO, Adobe & PC Tools</title>  
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />  
  <style>  
    :root {  
      --bg-dark: #0b0f17;  
      --bg-card: #131a26;  
      --bg-card-hover: #192232;  
      --border-color: rgba(255, 255, 255, 0.08);  
      --text-main: #f3f6fc;  
      --text-muted: #9aa7bd;  
      --accent-blue: #1d9bf0;  
      --accent-blue-hover: #1385d2;  
      --bank-gold: #f5b942;  
      --bank-gold-dark: #d99b1e;  
      --tag-bg: rgba(29, 155, 240, 0.14);  
      --tag-text: #6ec2ff;  
    }  
  
    * {  
      box-sizing: border-box;  
      margin: 0;  
      padding: 0;  
      font-family: "Segoe UI", "Noto Sans Khmer", Tahoma, sans-serif;  
    }  
  
    body {  
      background-color: var(--bg-dark);  
      color: var(--text-main);  
      min-height: 100vh;  
      line-height: 1.5;  
    }  
  
    /* Top Bar */  
    .topbar {  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      flex-wrap: wrap;  
      gap: 12px;  
      padding: 14px 24px;  
      background: rgba(12, 17, 27, 0.92);  
      border-bottom: 1px solid var(--border-color);  
      position: sticky;  
      top: 0;  
      z-index: 50;  
      backdrop-filter: blur(10px);  
    }  
  
    .brand {  
      display: flex;  
      align-items: center;  
      gap: 10px;  
      font-weight: 700;  
      font-size: 18px;  
      color: #fff;  
      text-decoration: none;  
    }  
  
    .brand i {  
      color: var(--accent-blue);  
      font-size: 22px;  
    }  
  
    .top-actions {  
      display: flex;  
      align-items: center;  
      gap: 10px;  
      flex-wrap: wrap;  
    }  
  
    .btn-gold {  
      background: linear-gradient(135deg, var(--bank-gold), var(--bank-gold-dark));  
      color: #111;  
      border: none;  
      padding: 8px 14px;  
      border-radius: 8px;  
      font-weight: 700;  
      font-size: 13px;  
      cursor: pointer;  
      display: inline-flex;  
      align-items: center;  
      gap: 7px;  
      transition: transform 0.15s ease, filter 0.15s ease;  
    }  
  
    .btn-gold:hover {  
      filter: brightness(1.06);  
      transform: translateY(-1px);  
    }  
  
    .btn-telegram {  
      background: rgba(29, 155, 240, 0.16);  
      color: #6ec2ff;  
      border: 1px solid rgba(29, 155, 240, 0.35);  
      padding: 8px 14px;  
      border-radius: 8px;  
      font-weight: 600;  
      font-size: 13px;  
      text-decoration: none;  
      display: inline-flex;  
      align-items: center;  
      gap: 7px;  
      transition: background 0.15s ease;  
    }  
  
    .btn-telegram:hover {  
      background: rgba(29, 155, 240, 0.28);  
    }  
  
    /* Hero */  
    .hero {  
      text-align: center;  
      padding: 36px 20px 24px;  
      max-width: 860px;  
      margin: 0 auto;  
    }  
  
    .hero h1 {  
      font-size: 28px;  
      font-weight: 800;  
      margin-bottom: 8px;  
      color: #fff;  
    }  
  
    .hero p {  
      color: var(--text-muted);  
      font-size: 14px;  
      margin-bottom: 20px;  
    }  
  
    .search-wrap {  
      max-width: 560px;  
      margin: 0 auto 18px;  
      position: relative;  
    }  
  
    .search-wrap i {  
      position: absolute;  
      left: 14px;  
      top: 50%;  
      transform: translateY(-50%);  
      color: var(--text-muted);  
    }  
  
    .search-input {  
      width: 100%;  
      padding: 11px 14px 11px 40px;  
      border-radius: 10px;  
      border: 1px solid var(--border-color);  
      background: var(--bg-card);  
      color: var(--text-main);  
      font-size: 14px;  
      outline: none;  
    }  
  
    .search-input:focus {  
      border-color: var(--accent-blue);  
    }  
  
    /* Category Filters */  
    .filters {  
      display: flex;  
      justify-content: center;  
      flex-wrap: wrap;  
      gap: 8px;  
      margin-bottom: 10px;  
    }  
  
    .filter-btn {  
      background: var(--bg-card);  
      color: var(--text-muted);  
      border: 1px solid var(--border-color);  
      padding: 7px 14px;  
      border-radius: 20px;  
      font-size: 13px;  
      font-weight: 600;  
      cursor: pointer;  
      display: inline-flex;  
      align-items: center;  
      gap: 6px;  
      transition: all 0.15s ease;  
    }  
  
    .filter-btn:hover,  
    .filter-btn.active {  
      background: var(--accent-blue);  
      color: #fff;  
      border-color: var(--accent-blue);  
    }  
  
    /* Software Grid */  
    .container {  
      max-width: 1200px;  
      margin: 0 auto;  
      padding: 12px 20px 50px;  
    }  
  
    .grid {  
      display: grid;  
      grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));  
      gap: 16px;  
    }  
  
    .card {  
      background: var(--bg-card);  
      border: 1px solid var(--border-color);  
      border-radius: 12px;  
      padding: 16px;  
      display: flex;  
      flex-direction: column;  
      justify-content: space-between;  
      transition: transform 0.15s ease, background 0.15s ease, border-color 0.15s ease;  
    }  
  
    .card:hover {  
      background: var(--bg-card-hover);  
      border-color: rgba(29, 155, 240, 0.35);  
      transform: translateY(-2px);  
    }  
  
    .card-top {  
      display: flex;  
      align-items: flex-start;  
      gap: 12px;  
      margin-bottom: 10px;  
    }  
  
    .app-icon {  
      width: 44px;  
      height: 44px;  
      border-radius: 10px;  
      background: rgba(29, 155, 240, 0.15);  
      color: #6ec2ff;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      font-size: 20px;  
      flex-shrink: 0;  
    }  
  
    .cat-badge {  
      display: inline-block;  
      background: var(--tag-bg);  
      color: var(--tag-text);  
      font-size: 11px;  
      font-weight: 700;  
      padding: 2px 8px;  
      border-radius: 6px;  
      margin-bottom: 4px;  
    }  
  
    .app-title {  
      font-size: 15px;  
      font-weight: 700;  
      color: #fff;  
    }  
  
    .app-desc {  
      font-size: 12.5px;  
      color: var(--text-muted);  
      margin-bottom: 14px;  
    }  
  
    .card-footer {  
      display: flex;  
      align-items: center;  
      justify-content: space-between;  
      gap: 10px;  
      border-top: 1px solid var(--border-color);  
      padding-top: 12px;  
    }  
  
    .app-size {  
      font-size: 12px;  
      color: var(--text-muted);  
      font-weight: 600;  
    }  
  
    .dl-btn {  
      background: var(--accent-blue);  
      color: #fff;  
      border: none;  
      padding: 7px 12px;  
      border-radius: 8px;  
      font-size: 12.5px;  
      font-weight: 700;  
      cursor: pointer;  
      display: inline-flex;  
      align-items: center;  
      gap: 6px;  
      transition: background 0.15s ease;  
    }  
  
    .dl-btn:hover {  
      background: var(--accent-blue-hover);  
    }  
  
    /* Modal */  
    .modal-overlay {  
      position: fixed;  
      inset: 0;  
      background: rgba(0, 0, 0, 0.78);  
      display: none;  
      align-items: center;  
      justify-content: center;  
      padding: 16px;  
      z-index: 100;  
      overflow-y: auto;  
    }  
  
    .modal-overlay.show {  
      display: flex;  
    }  
  
    .modal-box {  
      background: #141c2b;  
      border: 1px solid rgba(255, 255, 255, 0.12);  
      border-radius: 14px;  
      width: 100%;  
      max-width: 440px;  
      padding: 20px;  
      text-align: center;  
      position: relative;  
      max-height: 92vh;  
      overflow-y: auto;  
    }  
  
    .modal-close {  
      position: absolute;  
      top: 12px;  
      right: 14px;  
      background: transparent;  
      border: none;  
      color: var(--text-muted);  
      font-size: 24px;  
      cursor: pointer;  
      line-height: 1;  
    }  
  
    .modal-close:hover {  
      color: #fff;  
    }  
  
    .qr-img {  
      width: 210px;  
      max-width: 100%;  
      height: auto;  
      border-radius: 10px;  
      border: 2px solid rgba(245, 185, 66, 0.45);  
      margin: 10px auto 12px;  
      display: block;  
      background: #0d131f;  
    }  
  
    .modal-box input[type="text"],  
    .modal-box textarea,  
    .modal-box input[type="file"] {  
      width: 100%;  
      border-radius: 8px;  
      border: 1px solid rgba(255, 255, 255, 0.14);  
      background: #0c111b;  
      color: #fff;  
      font-size: 13px;  
      outline: none;  
    }  
  
    .modal-box input[type="text"]:focus,  
    .modal-box textarea:focus {  
      border-color: var(--bank-gold);  
    }  
  
    .empty-state {  
      text-align: center;  
      color: var(--text-muted);  
      padding: 40px 16px;  
      grid-column: 1 / -1;  
    }  
  </style>  
</head>  
<body>  
  
  <header class="topbar">  
    <a href="#" class="brand">  
      <i class="fa-solid fa-layer-group"></i>  
      <span>KHAV PRoker.kh</span>  
    </a>  
    <div class="top-actions">  
      <button type="button" class="btn-gold" onclick="openQrModal('QR Code Bank')">  
        <i class="fa-solid fa-qrcode"></i> QR Code Bank  
      </button>  
      <a href="https://t.me/khakhav" target="_blank" rel="noopener" class="btn-telegram">  
        <i class="fa-brands fa-telegram"></i> Telegram  
      </a>  
    </div>  
  </header>  
  
  <section class="hero">  
    <h1>KHAV PRoker.kh - Windows ISO, Adobe &amp; PC Tools</h1>  
    <p>ទាញយក File Windows ISO, កម្មវិធី Adobe, Browsers និង Tools ផ្សេងៗដោយងាយស្រួល ព្រមទាំងមាន QR Bank សម្រាប់គាំទ្រសេវា។</p>  
  
    <div class="search-wrap">  
      <i class="fa-solid fa-magnifying-glass"></i>  
      <input type="text" id="searchInput" class="search-input" placeholder="ស្វែងរកឈ្មោះកម្មវិធី (ឧ. Windows 11, Photoshop, Chrome, WinTool)..." />  
    </div>  
  
    <div class="filters" id="categoryFilters">  
      <button type="button" class="filter-btn active" data-cat="All"><i class="fa-solid fa-border-all"></i> ទាំងអស់ (All)</button>  
      <button type="button" class="filter-btn" data-cat="Windows ISO"><i class="fa-brands fa-windows"></i> Windows ISO</button>  
      <button type="button" class="filter-btn" data-cat="Adobe"><i class="fa-solid fa-wand-magic-sparkles"></i> Adobe</button>  
      <button type="button" class="filter-btn" data-cat="Browsers"><i class="fa-solid fa-globe"></i> Browsers</button>  
      <button type="button" class="filter-btn" data-cat="PC Tools"><i class="fa-solid fa-screwdriver-wrench"></i> PC Tools</button>  
      <button type="button" class="filter-btn" data-cat="Office"><i class="fa-solid fa-file-word"></i> Office</button>  
    </div>  
  </section>  
  
  <main class="container">  
    <div class="grid" id="softwareGrid"></div>  
  </main>  
  
  <!-- QR & Email Form Modal -->  
  <div class="modal-overlay" id="qrModal" onclick="closeQrOutside(event)">  
    <div class="modal-box">  
      <button type="button" class="modal-close" onclick="closeQrModal()" title="បិទ">&times;</button>  
      <h3 style="margin-top: 0;"><i class="fa-solid fa-qrcode" style="color: var(--bank-gold);"></i> QR Code Bank</h3>  
  
      <img src="./QR.jpg" alt="QR.jpg" class="qr-img" onerror="this.alt='សូម Upload រូប QR.jpg ចូល Repository របស់បង'" />  
  
      <a href="./QR.jpg" download="QR.jpg" class="dl-btn" style="width: 100%; justify-content: center; text-decoration: none; margin-bottom: 10px;">  
        <i class="fa-solid fa-download"></i> ដោនឡូត QR Code  
      </a>  
  
      <form action="https://formsubmit.co/khakhav0022@gmail.com" method="POST" enctype="multipart/form-data" style="text-align: left;">  
        <input type="hidden" name="_subject" value="ការបង់ប្រាក់កម្មវិធីថ្មី - KHAV" />  
        <input type="hidden" name="_captcha" value="false" />  
  
        <label style="display: block; font-size: 12px; margin-bottom: 3px;">កម្មវិធីដែលបានទិញ / ដោនឡូត:</label>  
        <input type="text" id="qrAppName" name="app_name" placeholder="ឧ. Windows 10 Server Pro / Adobe Premiere Pro 2025" required style="padding: 7px 9px; margin-bottom: 7px;" />  
  
        <label style="display: block; font-size: 12px; margin-bottom: 3px;">សារ / ព័ត៌មានបន្ថែម:</label>  
        <textarea name="message" rows="2" placeholder="ខ្ញុំបានបាញ់លុយរួចហើយ សូមផ្ញើសោ / link ដោនឡូត..." required style="padding: 7px 9px; margin-bottom: 7px; resize: vertical;"></textarea>  
  
        <label style="display: block; font-size: 12px; margin-bottom: 3px;">ភ្ជាប់រូប Bill បាញ់លុយ (JPG / PNG):</label>  
        <input type="file" name="attachment" accept="image/*" required style="padding: 6px; margin-bottom: 10px;" />  
  
        <button type="submit" class="dl-btn" style="width: 100%; justify-content: center;">  
          <i class="fa-solid fa-paper-plane"></i> ផ្ញើ Bill &amp; សារទៅ Email  
        </button>  
      </form>  
  
      <button type="button" class="dl-btn" style="width: 100%; justify-content: center; margin-top: 8px; background: #263248;" onclick="closeQrModal()">  
        យល់ព្រម / បិទ  
      </button>  
    </div>  
  </div>  
  
  <script>  
    const softwareList = [  
      {  
        name: "Windows 10 Server Pro 24H2 (Official ISO)",  
        category: "Windows ISO",  
        size: "5.4 GB",  
        icon: "fa-brands fa-windows",  
        desc: "File ISO ស្តង់ដារសម្រាប់តម្លើង Windows លើ PC និង Server ងាយស្រួល។"  
      },  
      {  
        name: "Windows 10 Server 22H2 (TPM)",  
        category: "Windows ISO",  
        size: "4.7 GB",  
        icon: "fa-brands fa-windows",  
        desc: "កំណែ Windows ស្ថេរភាពល្អ សម្រាប់ការងារប្រចាំថ្ងៃ និង Server។"  
      },  
      {  
        name: "Adobe Photoshop 2025",  
        category: "Adobe",  
        size: "3.2 GB",  
        icon: "fa-solid fa-image",  
        desc: "កែរូបភាព រចនា Banner និងជំនួយ AI សម្រាប់អ្នកឌីហ្សាញ។"  
      },  
      {  
        name: "Adobe Premiere Pro 2025",  
        category: "Adobe",  
        size: "4.1 GB",  
        icon: "fa-solid fa-film",  
        desc: "កាត់តវីដេអូ ដាក់ Effect និង Color Grading រហ័ស។"  
      },  
      {  
        name: "Adobe Illustrator 2025",  
        category: "Adobe",  
        size: "2.4 GB",  
        icon: "fa-solid fa-pen-nib",  
        desc: "រចនា Vector, Logo និង Graphic គ្រប់ទំហំ។"  
      },  
      {  
        name: "Microsoft Office 2021 Pro Plus",  
        category: "Office",  
        size: "4.3 GB",  
        icon: "fa-solid fa-file-word",  
        desc: "រួមមាន Word, Excel, PowerPoint សម្រាប់ការិយាល័យ និងសិក្សា។"  
      },  
      {  
        name: "Google Chrome & Brave Browser",  
        category: "Browsers",  
        size: "180 MB",  
        icon: "fa-solid fa-globe",  
        desc: "កម្មវិធីរុករកអ៊ីនធឺណិតល្បឿនលឿន និងសុវត្ថិភាព។"  
      },  
      {  
        name: "WinTool PC Optimizer",  
        category: "PC Tools",  
        size: "65 MB",  
        icon: "fa-solid fa-screwdriver-wrench",  
        desc: "ជួយសម្អាត ត្រួតពិនិត្យ និងបង្កើនល្បឿនម៉ាស៊ីន Windows។"  
      }  
    ];  
  
    let selectedCategory = "All";  
    const gridEl = document.getElementById("softwareGrid");  
    const searchInput = document.getElementById("searchInput");  
    const filterButtons = document.querySelectorAll(".filter-btn");  
    const qrModal = document.getElementById("qrModal");  
    const qrAppNameInput = document.getElementById("qrAppName");  
  
    function openQrModal(appName = "") {  
      if (qrAppNameInput && appName) {  
        qrAppNameInput.value = appName;  
      }  
      qrModal.classList.add("show");  
    }  
  
    function closeQrModal() {  
      qrModal.classList.remove("show");  
    }  
  
    function closeQrOutside(event) {  
      if (event.target === qrModal) {  
        closeQrModal();  
      }  
    }  
  
    function renderSoftware() {  
      const query = searchInput.value.trim().toLowerCase();  
      const filtered = softwareList.filter((item) => {  
        const matchCat = selectedCategory === "All" || item.category === selectedCategory;  
        const matchQuery =  
          !query ||  
          item.name.toLowerCase().includes(query) ||  
          item.category.toLowerCase().includes(query) ||  
          item.desc.toLowerCase().includes(query);  
        return matchCat && matchQuery;  
      });  
  
      if (filtered.length === 0) {  
        gridEl.innerHTML = `<div class="empty-state">រកមិនឃើញកម្មវិធីដែលបងស្វែងរកទេ។</div>`;  
        return;  
      }  
  
      gridEl.innerHTML = filtered  
        .map(  
          (item) => `  
          <div class="card">  
            <div>  
              <div class="card-top">  
                <div class="app-icon"><i class="${item.icon}"></i></div>  
                <div>  
                  <span class="cat-badge">${item.category}</span>  
                  <div class="app-title">${item.name}</div>  
                </div>  
              </div>  
              <p class="app-desc">${item.desc}</p>  
            </div>  
            <div class="card-footer">  
              <span class="app-size"><i class="fa-solid fa-hard-drive"></i> ${item.size}</span>  
              <button type="button" class="dl-btn" onclick="openQrModal('${item.name.replace(/'/g, "\\'")}')">  
                <i class="fa-solid fa-download"></i> Download  
              </button>  
            </div>  
          </div>  
        `  
        )  
        .join("");  
    }  
  
    filterButtons.forEach((btn) => {  
      btn.addEventListener("click", () => {  
        filterButtons.forEach((b) => b.classList.remove("active"));  
        btn.classList.add("active");  
        selectedCategory = btn.getAttribute("data-cat");  
        renderSoftware();  
      });  
    });  
  
    searchInput.addEventListener("input", renderSoftware);  
    renderSoftware();  
  </script>  
</body>  
</html>  
