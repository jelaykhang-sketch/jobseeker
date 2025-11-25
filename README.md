<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <title>JobFinder — Tìm việc cho sinh viên</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    .nav-active { background-color: #eef2ff; }
    /* simple modal backdrop */
    .modal-backdrop { background: rgba(0,0,0,0.45); }
  </style>
</head>
<body class="bg-gray-50 text-gray-900">

  <!-- Header -->
  <header class="bg-white shadow sticky top-0 z-30">
    <div class="max-w-6xl mx-auto px-4 py-4 flex items-center justify-between">
      <div>
        <div class="text-2xl font-bold text-indigo-600">JobFinder</div>
        <div class="text-xs text-gray-500 -mt-1">Prototype — tìm việc minh bạch cho sinh viên</div>
      </div>
      <nav class="flex gap-2 items-center text-sm">
        <button id="nav-home" class="px-3 py-2 rounded" onclick="showView('home')">Trang chủ</button>
        <button id="nav-jobs" class="px-3 py-2 rounded" onclick="showView('jobs')">Việc làm</button>
        <button id="nav-cv" class="px-3 py-2 rounded" onclick="showView('cv')">Tạo CV</button>
        <button id="nav-quiz" class="px-3 py-2 rounded" onclick="showView('quiz')">Test nghề</button>
        <button id="nav-tracker" class="px-3 py-2 rounded" onclick="showView('tracker')">Theo dõi</button>
      </nav>
    </div>
  </header>

  <!-- Hero Search -->
  <section class="max-w-6xl mx-auto px-4 mt-6">
    <div class="bg-white p-6 rounded-xl shadow flex flex-col md:flex-row gap-4 items-center">
      <div class="flex-1">
        <h1 class="text-2xl md:text-3xl font-bold">Tìm việc phù hợp — nhanh & minh bạch</h1>
        <p class="text-sm text-gray-600 mt-1">Tìm theo tên công việc, công ty hoặc địa điểm.</p>
      </div>
      <div class="w-full md:w-2/3">
        <div class="flex gap-2">
          <input id="searchInput" type="text" placeholder="VD: Frontend, Logistics, Marketing..." class="flex-1 border rounded-lg px-4 py-3 shadow-sm" />
          <button onclick="showView('jobs'); renderJobs();" class="px-4 py-3 bg-indigo-600 text-white rounded-lg">Tìm</button>
        </div>
      </div>
    </div>
  </section>

  <!-- Views container -->
  <main class="max-w-6xl mx-auto px-4 mt-6 pb-12">

    <!-- HOME -->
    <section id="view-home" class="">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="md:col-span-2 space-y-4">
          <h2 class="text-xl font-semibold">Việc làm nổi bật</h2>
          <div id="featured-jobs" class="grid gap-4"></div>
        </div>

        <aside class="bg-white p-4 rounded-xl shadow">
          <h3 class="font-semibold mb-2">Vì sao dùng JobFinder?</h3>
          <ul class="text-sm list-disc ml-5 text-gray-700 space-y-1">
            <li>Minh bạch mức lương & quyền lợi</li>
            <li>Giao diện đơn giản, phù hợp sinh viên</li>
            <li>Tạo CV & theo dõi trạng thái nộp hồ sơ</li>
          </ul>
          <button class="mt-4 w-full px-3 py-2 bg-indigo-600 text-white rounded" onclick="showView('cv')">Tạo CV ngay</button>
        </aside>
      </div>

      <div class="mt-8 bg-white p-4 rounded-xl shadow">
        <h3 class="font-semibold mb-2">Bảng tin</h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-sm text-gray-700">
          <div class="p-3 border rounded">Mẹo phỏng vấn: Dùng phương pháp STAR để trả lời.</div>
          <div class="p-3 border rounded">Workshop CV: 15/12/2025 - Đăng ký sớm.</div>
          <div class="p-3 border rounded">Tuyển dụng: Nhiều vị trí remote tháng này.</div>
        </div>
      </div>
    </section>

    <!-- JOBS -->
    <section id="view-jobs" class="hidden">
      <div class="mb-4">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
          <div class="flex gap-2 items-center flex-wrap">
            <span class="text-sm text-gray-600">Lọc theo ngành:</span>
            <div id="categories" class="flex gap-2 flex-wrap"></div>
          </div>
          <div class="text-sm text-gray-600">Kết quả: <span id="jobs-count">0</span></div>
        </div>
      </div>

      <div id="job-list" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- CV -->
    <section id="view-cv" class="hidden">
      <div class="bg-white p-6 rounded-xl shadow max-w-2xl">
        <h2 class="text-xl font-semibold mb-3">Trình tạo CV cơ bản</h2>
        <div class="space-y-3">
          <input id="cv-name" class="w-full border p-2 rounded" placeholder="Họ và tên" />
          <input id="cv-email" class="w-full border p-2 rounded" placeholder="Email" />
          <input id="cv-phone" class="w-full border p-2 rounded" placeholder="Số điện thoại" />
          <input id="cv-edu" class="w-full border p-2 rounded" placeholder="Học vấn" />
          <input id="cv-skill" class="w-full border p-2 rounded" placeholder="Kỹ năng (phân cách bởi dấu phẩy)" />
          <textarea id="cv-summary" rows="3" class="w-full border p-2 rounded" placeholder="Tóm tắt ngắn (1-2 câu)"></textarea>

          <div class="flex gap-2">
            <button class="px-4 py-2 bg-indigo-600 text-white rounded" onclick="downloadCV()">Tải CV (.txt)</button>
            <button class="px-4 py-2 border rounded" onclick="saveCVLocal()">Lưu CV (Local)</button>
            <button class="px-4 py-2 border rounded" onclick="clearCvForm()">Xóa</button>
          </div>
        </div>

        <div class="mt-4 bg-gray-50 p-4 rounded text-sm">
          <div class="font-medium" id="cv-preview-name"></div>
          <div id="cv-preview-contact" class="text-gray-600 text-sm"></div>
          <div class="mt-2"><strong>Học vấn:</strong> <span id="cv-preview-edu"></span></div>
          <div class="mt-1"><strong>Kỹ năng:</strong> <span id="cv-preview-skill"></span></div>
          <div class="mt-1"><strong>Tóm tắt:</strong> <span id="cv-preview-summary"></span></div>
        </div>
      </div>
    </section>

    <!-- QUIZ -->
    <section id="view-quiz" class="hidden">
      <div class="bg-white p-6 rounded-xl shadow max-w-2xl">
        <h2 class="text-xl font-semibold mb-3">Trắc nghiệm định hướng nghề (ngắn)</h2>
        <div class="space-y-4">
          <div>
            <div class="font-medium mb-1">1) Bạn thích làm việc với?</div>
            <select id="q1" class="w-full border p-2 rounded">
              <option value="">-- Chọn --</option>
              <option value="people">Con người</option>
              <option value="process">Quy trình/Logistics</option>
              <option value="tech">Công nghệ</option>
            </select>
          </div>

          <div>
            <div class="font-medium mb-1">2) Hoạt động yêu thích?</div>
            <select id="q2" class="w-full border p-2 rounded">
              <option value="">-- Chọn --</option>
              <option value="hands-on">Thực tế</option>
              <option value="coding">Lập trình</option>
              <option value="guiding">Hướng dẫn/Giảng dạy</option>
            </select>
          </div>

          <div>
            <div class="font-medium mb-1">3) Mục tiêu nghề nghiệp?</div>
            <select id="q3" class="w-full border p-2 rounded">
              <option value="">-- Chọn --</option>
              <option value="stability">Ổn định</option>
              <option value="growth">Phát triển nhanh</option>
              <option value="flexibility">Linh hoạt</option>
            </select>
          </div>

          <div class="flex gap-2">
            <button class="px-4 py-2 bg-indigo-600 text-white rounded" onclick="runQuiz()">Xem gợi ý</button>
            <button class="px-4 py-2 border rounded" onclick="resetQuiz()">Làm lại</button>
          </div>

          <div id="quiz-result" class="mt-2 text-green-700 font-medium"></div>
        </div>
      </div>
    </section>

    <!-- TRACKER -->
    <section id="view-tracker" class="hidden">
      <div class="bg-white p-6 rounded-xl shadow">
        <h2 class="text-xl font-semibold mb-4">Theo dõi trạng thái hồ sơ</h2>
        <div id="app-list" class="grid gap-3"></div>
      </div>
    </section>

  </main>

  <!-- Modals -->
  <div id="modal-root"></div>

  <!-- Footer -->
  <footer class="text-center text-sm text-gray-500 py-6">Prototype — bạn có thể lưu dữ liệu lên server sau này. Bản HTML thuần.</footer>

<script>
/* ========================= DATA (many jobs) ========================= */
const JOBS = [
  { id: 'j1', title: 'Nhân viên Marketing', company: 'FPT Software', location: 'TP. Hồ Chí Minh', salary: '8 - 12 triệu', type:'Full-time', category: 'Marketing', desc: 'Lên kế hoạch nội dung, chạy quảng cáo, phân tích dữ liệu.' },
  { id: 'j2', title: 'Chuyên viên Kinh doanh', company: 'Viettel', location: 'Hà Nội', salary: '10 - 15 triệu + hoa hồng', type:'Full-time', category: 'Kinh doanh', desc: 'Tư vấn khách hàng, chốt hợp đồng, chăm sóc sau bán.' },
  { id: 'j3', title: 'Lập trình viên Frontend', company: 'Shopee', location: 'TP. Hồ Chí Minh', salary: '20 - 35 triệu', type:'Hybrid', category: 'CNTT', desc: 'Phát triển giao diện web, tối ưu hiệu suất.' },
  { id: 'j4', title: 'Nhân viên Bán hàng', company: 'Thế Giới Di Động', location: 'Đồng Nai', salary: '7 - 10 triệu', type:'Full-time', category: 'Bán hàng', desc: 'Tư vấn sản phẩm, hỗ trợ khách hàng, quản lý kho.' },
  { id: 'j5', title: 'Data Analyst', company: 'Grab', location: 'TP. Hồ Chí Minh', salary: '18 - 28 triệu', type:'Full-time', category: 'CNTT', desc: 'Trực quan hóa dữ liệu, xây dashboard, phân tích insight.' },
  { id: 'j6', title: 'Trợ giảng Tiếng Anh', company: 'VUS', location: 'Hồ Chí Minh', salary: '6 - 12 triệu', type:'Part-time', category: 'Giáo dục', desc: 'Hỗ trợ giáo viên chính, chấm bài, theo dõi học sinh.' },
  { id: 'j7', title: 'DevOps Engineer (Junior)', company: 'LogiX', location: 'HCM (Hybrid)', salary: '18 - 25 triệu', type:'Full-time', category: 'CNTT', desc: 'Quản trị hạ tầng, CI/CD, tối ưu deploy.' },
  { id: 'j8', title: 'SEO Specialist', company: 'StartupX', location: 'Remote', salary: '8 - 15 triệu', type:'Remote', category: 'Marketing', desc: 'Tối ưu nội dung, lên chiến lược SEO.' },
  { id: 'j9', title: 'Nhân viên logistics', company: 'TransMove', location: 'Bình Dương', salary: '6 - 9 triệu', type:'Full-time', category: 'Logistics', desc: 'Quản lý kho, điều phối vận chuyển.' },
  { id: 'j10', title: 'Tester (Manual)', company: 'FinTech Co.', location: 'Hà Nội', salary: '10 - 14 triệu', type:'Full-time', category: 'CNTT', desc: 'Kiểm thử chức năng, viết test case.' },
  { id: 'j11', title: 'Chuyên viên HR', company: 'ABC Corp', location: 'HCM', salary: '9 - 13 triệu', type:'Full-time', category: 'Nhân sự', desc: 'Tuyển dụng, đào tạo, xây chính sách nhân sự.' },
  { id: 'j12', title: 'Graphic Designer', company: 'DesignHub', location: 'HCM', salary: '10 - 18 triệu', type:'Hybrid', category: 'Thiết kế', desc: 'Thiết kế visual cho chiến dịch, social.' }
];

const CATEGORIES = ['Tất cả','CNTT','Marketing','Kinh doanh','Bán hàng','Giáo dục','Logistics','Nhân sự','Thiết kế'];

/* ========================= STATE ========================= */
let state = {
  view: 'home',
  query: '',
  category: 'Tất cả',
  applications: JSON.parse(localStorage.getItem('jf_applications') || '[]'),
  savedCv: JSON.parse(localStorage.getItem('jf_cv') || 'null')
};

/* ========================= UTIL & VIEW CONTROL ========================= */

function showView(view) {
  state.view = view;
  document.querySelectorAll('[id^="view-"]').forEach(el => el.classList.add('hidden'));
  document.getElementById('view-' + view).classList.remove('hidden');

  document.querySelectorAll('nav button').forEach(b => b.classList.remove('nav-active'));
  const navBtn = document.getElementById('nav-' + view);
  if (navBtn) navBtn.classList.add('nav-active');

  if (view === 'home') renderFeatured();
  if (view === 'jobs') renderJobs();
  if (view === 'tracker') renderApplications();
  if (view === 'cv') loadCvToForm();
}

function init() {
  renderCategories();
  renderFeatured();
  attachGlobalHandlers();
  showView('home');
}

/* ========================= RENDER CATEGORIES ========================= */

function renderCategories() {
  const box = document.getElementById('categories');
  box.innerHTML = '';
  CATEGORIES.forEach(cat => {
    const btn = document.createElement('button');
    btn.className = `px-3 py-1 rounded-full text-sm border ${state.category===cat ? 'bg-indigo-600 text-white' : 'bg-white'}`;
    btn.textContent = cat;
    btn.onclick = () => { state.category = cat; renderCategories(); renderJobs(); };
    box.appendChild(btn);
  });
}

/* ========================= RENDER JOBS ========================= */

function getFilteredJobs() {
  const q = (document.getElementById('searchInput').value || '').toLowerCase().trim();
  return JOBS.filter(job => {
    const matchQuery = job.title.toLowerCase().includes(q) || job.company.toLowerCase().includes(q) || job.location.toLowerCase().includes(q);
    const matchCat = state.category === 'Tất cả' || job.category === state.category;
    return matchQuery && matchCat;
  });
}

function renderJobs() {
  const list = document.getElementById('job-list');
  const filtered = getFilteredJobs();
  document.getElementById('jobs-count').innerText = filtered.length;
  list.innerHTML = '';
  if (filtered.length === 0) {
    list.innerHTML = '<div class="p-6 bg-white rounded-xl text-center text-gray-500">Không tìm thấy công việc phù hợp.</div>';
    return;
  }
  filtered.forEach(job => {
    const card = document.createElement('div');
    card.className = 'p-4 bg-white rounded-2xl shadow border hover:shadow-lg transition';
    card.innerHTML = `
      <div class="flex justify-between items-start">
        <div>
          <h3 class="text-lg font-semibold">${job.title}</h3>
          <div class="text-sm text-gray-600">${job.company} • ${job.location}</div>
        </div>
        <div class="text-right">
          <div class="text-indigo-600 font-medium">💰 ${job.salary}</div>
          <div class="text-xs text-gray-500 mt-1">${job.type}</div>
        </div>
      </div>
      <p class="mt-3 text-sm text-gray-700">${job.desc}</p>
      <div class="mt-4 flex gap-2">
        <button class="px-3 py-2 bg-blue-600 text-white rounded" onclick="openDetail('${job.id}')">Xem chi tiết</button>
        <button class="px-3 py-2 border rounded" onclick="openApplyModal('${job.id}')">Ứng tuyển</button>
      </div>
    `;
    list.appendChild(card);
  });
}

/* ========================= FEATURED (home) ========================= */

function renderFeatured() {
  const box = document.getElementById('featured-jobs');
  box.innerHTML = '';
  JOBS.slice(0,4).forEach(job => {
    const el = document.createElement('div');
    el.className = 'p-4 bg-white rounded-xl border shadow';
    el.innerHTML = `
      <div class="flex justify-between">
        <div>
          <div class="font-semibold">${job.title}</div>
          <div class="text-sm text-gray-600">${job.company} • ${job.location}</div>
        </div>
        <div class="text-right">
          <div class="text-indigo-600 font-medium">${job.salary}</div>
          <div class="text-xs text-gray-500">${job.type}</div>
        </div>
      </div>
      <p class="mt-2 text-sm text-gray-700">${job.desc}</p>
      <div class="mt-3 flex gap-2">
        <button class="px-3 py-2 bg-indigo-600 text-white rounded" onclick="openDetail('${job.id}')">Xem</button>
        <button class="px-3 py-2 border rounded" onclick="openApplyModal('${job.id}')">Nộp CV</button>
      </div>
    `;
    box.appendChild(el);
  });
}

/* ========================= MODALS (detail & apply) ========================= */

function openDetail(jobId) {
  const job = JOBS.find(j => j.id === jobId);
  if (!job) return;
  const modal = createModal(`
    <div class="bg-white rounded-xl max-w-2xl p-6">
      <div class="flex justify-between items-start">
        <div>
          <h3 class="text-2xl font-semibold">${job.title}</h3>
          <div class="text-sm text-gray-600">${job.company} • ${job.location}</div>
        </div>
        <div class="text-indigo-600 font-medium">${job.salary}</div>
      </div>
      <div class="mt-4 text-gray-700">
        <p><strong>Mô tả:</strong> ${job.desc}</p>
        <p class="mt-2"><strong>Loại:</strong> ${job.type} • <strong>Ngành:</strong> ${job.category}</p>
      </div>
      <div class="mt-4 flex gap-2">
        <button class="px-3 py-2 bg-blue-600 text-white rounded" onclick="openApplyModal('${job.id}'); closeModal()">Ứng tuyển</button>
        <button class="px-3 py-2 border rounded" onclick="closeModal()">Đóng</button>
      </div>
    </div>
  `);
  showModal(modal);
}

function openApplyModal(jobId) {
  const job = JOBS.find(j => j.id === jobId);
  if (!job) return;
  const existingCv = JSON.parse(localStorage.getItem('jf_cv') || 'null') || {};
  const modal = createModal(`
    <div class="bg-white rounded-xl max-w-xl p-6">
      <h3 class="text-xl font-semibold">Ứng tuyển: ${job.title}</h3>
      <div class="mt-3 space-y-2">
        <input id="apply-name" class="w-full border p-2 rounded" placeholder="Họ và tên" value="${escapeHtml(existingCv.name||'')}" />
        <input id="apply-email" class="w-full border p-2 rounded" placeholder="Email" value="${escapeHtml(existingCv.email||'')}" />
        <input id="apply-phone" class="w-full border p-2 rounded" placeholder="Số điện thoại" value="${escapeHtml(existingCv.phone||'')}" />
        <textarea id="apply-note" class="w-full border p-2 rounded" rows="3" placeholder="Ghi chú (tùy chọn)"></textarea>
      </div>
      <div class="mt-4 flex gap-2">
        <button class="px-3 py-2 bg-green-600 text-white rounded" onclick="submitApplication('${job.id}'); closeModal()">Nộp CV</button>
        <button class="px-3 py-2 border rounded" onclick="closeModal()">Hủy</button>
      </div>
    </div>
  `);
  showModal(modal);
}

/* modal helpers */
function createModal(htmlContent){
  const root = document.getElementById('modal-root');
  const container = document.createElement('div');
  container.className = 'fixed inset-0 flex items-center justify-center modal-backdrop';
  container.innerHTML = `<div class="max-h-[90vh] overflow-auto p-4">${htmlContent}</div>`;
  container.onclick = (e) => { if (e.target === container) closeModal(); };
  return container;
}
function showModal(element) {
  const root = document.getElementById('modal-root');
  root.innerHTML = '';
  root.appendChild(element);
  document.body.style.overflow = 'hidden';
}
function closeModal() {
  const root = document.getElementById('modal-root');
  root.innerHTML = '';
  document.body.style.overflow = '';
}

function escapeHtml(s){
  if(!s) return '';
  return s.replaceAll('&','&amp;').replaceAll('<','&lt;').replaceAll('>','&gt;').replaceAll('"','&quot;');
}

/* ========================= APPLICATIONS: submit & render ========================= */

function submitApplication(jobId) {
  const name = (document.getElementById('apply-name') || {}).value || '';
  const email = (document.getElementById('apply-email') || {}).value || '';
  const phone = (document.getElementById('apply-phone') || {}).value || '';
  const note = (document.getElementById('apply-note') || {}).value || '';

  if (!name || !email) {
    alert('Vui lòng điền ít nhất tên và email để nộp CV.');
    return;
  }

  const job = JOBS.find(j=>j.id===jobId);
  const app = {
    id: Date.now(),
    jobId,
    jobTitle: job.title,
    company: job.company,
    appliedAt: new Date().toLocaleDateString(),
    status: 'Submitted',
    applicant: { name, email, phone, note }
  };

  state.applications.unshift(app);
  localStorage.setItem('jf_applications', JSON.stringify(state.applications));
  alert('Nộp CV thành công!');
  showView('tracker');
  renderApplications();
}

function renderApplications() {
  const box = document.getElementById('app-list');
  box.innerHTML = '';
  if (!state.applications || state.applications.length === 0) {
    box.innerHTML = '<div class="p-4 bg-white border rounded">Bạn chưa nộp CV nào.</div>';
    return;
  }
  state.applications.forEach(a => {
    const el = document.createElement('div');
    el.className = 'p-4 bg-white border rounded';
    el.innerHTML = `
      <div class="flex justify-between items-start">
        <div>
          <div class="font-medium">${a.jobTitle} • ${a.company}</div>
          <div class="text-sm text-gray-600">Nộp: ${a.appliedAt}</div>
          <div class="text-sm mt-2">Ứng viên: ${a.applicant.name} • ${a.applicant.email} ${a.applicant.phone? '• '+a.applicant.phone : ''}</div>
          ${a.applicant.note? `<div class="text-xs text-gray-600 mt-1">Ghi chú: ${escapeHtml(a.applicant.note)}</div>` : ''}
        </div>
        <div class="flex flex-col gap-2 items-end">
          <select onchange="changeAppStatus(${a.id}, this.value)" class="border rounded p-1 text-sm">
            <option ${a.status==='Submitted'?'selected':''}>Submitted</option>
            <option ${a.status==='Pending'?'selected':''}>Pending</option>
            <option ${a.status==='Interview'?'selected':''}>Interview</option>
            <option ${a.status==='Rejected'?'selected':''}>Rejected</option>
            <option ${a.status==='Hired'?'selected':''}>Hired</option>
          </select>
          <button class="text-xs px-2 py-1 border rounded" onclick="copyApp(${a.id})">Sao chép</button>
        </div>
      </div>
    `;
    box.appendChild(el);
  });
}

function changeAppStatus(id, status) {
  state.applications = state.applications.map(a => a.id === id ? {...a, status} : a);
  localStorage.setItem('jf_applications', JSON.stringify(state.applications));
  renderApplications();
}

function copyApp(id) {
  const app = state.applications.find(a => a.id === id);
  if (!app) return;
  navigator.clipboard.writeText(JSON.stringify(app, null, 2));
  alert('Đã sao chép chi tiết ứng tuyển.');
}

/* ========================= CV Download & Save ========================= */

function downloadCV() {
  const name = document.getElementById('cv-name').value || '';
  const email = document.getElementById('cv-email').value || '';
  const phone = document.getElementById('cv-phone').value || '';
  const edu = document.getElementById('cv-edu').value || '';
  const skill = document.getElementById('cv-skill').value || '';
  const sum = document.getElementById('cv-summary').value || '';

  const content = `Tên: ${name}\nEmail: ${email}\nSĐT: ${phone}\n\nHọc vấn:\n${edu}\n\nKỹ năng:\n${skill}\n\nTóm tắt:\n${sum}\n`;
  const blob = new Blob([content], {type:'text/plain;charset=utf-8'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = (name || 'cv') + '.txt';
  a.click();
  URL.revokeObjectURL(a.href);
}

function saveCVLocal() {
  const cv = {
    name: document.getElementById('cv-name').value || '',
    email: document.getElementById('cv-email').value || '',
    phone: document.getElementById('cv-phone').value || '',
    edu: document.getElementById('cv-edu').value || '',
    skill: document.getElementById('cv-skill').value || '',
    summary: document.getElementById('cv-summary').value || ''
  };
  localStorage.setItem('jf_cv', JSON.stringify(cv));
  state.savedCv = cv;
  alert('Đã lưu CV vào trình duyệt (local).');
  loadCvToForm();
}

function loadCvToForm() {
  const cv = JSON.parse(localStorage.getItem('jf_cv') || 'null') || {};
  document.getElementById('cv-name').value = cv.name || '';
  document.getElementById('cv-email').value = cv.email || '';
  document.getElementById('cv-phone').value = cv.phone || '';
  document.getElementById('cv-edu').value = cv.edu || '';
  document.getElementById('cv-skill').value = cv.skill || '';
  document.getElementById('cv-summary').value = cv.summary || '';
  updateCvPreview();
}

function clearCvForm() {
  ['cv-name','cv-email','cv-phone','cv-edu','cv-skill','cv-summary'].forEach(id => document.getElementById(id).value = '');
  updateCvPreview();
}

function updateCvPreview() {
  document.getElementById('cv-preview-name').innerText = document.getElementById('cv-name').value || '';
  document.getElementById('cv-preview-contact').innerText = (document.getElementById('cv-email').value || '') + (document.getElementById('cv-phone').value ? ' • '+document.getElementById('cv-phone').value : '');
  document.getElementById('cv-preview-edu').innerText = document.getElementById('cv-edu').value || '';
  document.getElementById('cv-preview-skill').innerText = document.getElementById('cv-skill').value || '';
  document.getElementById('cv-preview-summary').innerText = document.getElementById('cv-summary').value || '';
}

/* attach form preview updates */
function attachGlobalHandlers(){
  document.getElementById('searchInput').addEventListener('input', () => { renderJobs(); });
  ['cv-name','cv-email','cv-phone','cv-edu','cv-skill','cv-summary'].forEach(id=>{
    document.getElementById(id).addEventListener('input', updateCvPreview);
  });
}

/* ========================= QUIZ ========================= */

function runQuiz(){
  const q1 = document.getElementById('q1').value;
  const q2 = document.getElementById('q2').value;
  const q3 = document.getElementById('q3').value;
  if(!q1 || !q2 || !q3){ alert('Vui lòng trả lời đủ 3 câu.'); return; }

  let score = { logistics:0, tech:0, teaching:0, marketing:0 };
  if(q1==='people') { teaching+=0; score.teaching += 2; score.marketing += 1; }
  if(q1==='process') score.logistics += 2;
  if(q1==='tech') score.tech += 2;

  if(q2==='hands-on') score.logistics += 1;
  if(q2==='coding') score.tech += 2;
  if(q2==='guiding') score.teaching += 1;

  if(q3==='stability') score.logistics += 1;
  if(q3==='growth') score.tech += 2;
  if(q3==='flexibility') score.teaching += 1;

  const top = Object.entries(score).sort((a,b)=>b[1]-a[1])[0][0];
  const msgs = {
    logistics: 'Gợi ý: Logistics / Supply Chain / Operations.',
    tech: 'Gợi ý: Công nghệ — thử Frontend / QA / IT Support.',
    teaching: 'Gợi ý: Dạy kèm / Trợ giảng / Đào tạo.',
    marketing: 'Gợi ý: Marketing / Nội dung / SEO.'
  };
  document.getElementById('quiz-result').innerText = msgs[top] || 'Gợi ý: Thử nhiều vị trí để biết sở thích.';
}

function resetQuiz(){
  document.getElementById('q1').value='';
  document.getElementById('q2').value='';
  document.getElementById('q3').value='';
  document.getElementById('quiz-result').innerText='';
}

/* ========================= INITIALIZE ========================= */
(function(){
  // load saved applications & cv
  state.applications = JSON.parse(localStorage.getItem('jf_applications') || '[]');
  init();
})();
</script>

</body>
</html>
