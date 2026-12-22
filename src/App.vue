<template>
  <main class="nan-container">
    <!-- วงแสงตกแต่งพื้นหลัง -->
    <div class="bg-orb orb-1"></div>
    <div class="bg-orb orb-2"></div>

    <div class="card">
      <!-- ส่วนหัวแบบมีพื้นหลังไล่เฉดสี -->
      <header class="header">
        <div class="header-pattern"></div>
        <span class="badge">
          <span class="dot"></span>
          NAN, THAILAND
        </span>
        <h1 class="title">ที่เที่ยวในจังหวัดน่าน</h1>
        <p class="subtitle">สัมผัสเสน่ห์ล้านนาตะวันออก ขุนเขา และสายหมอก</p>
        <div class="author-pill">
          <span>จัดทำโดย</span>
          <strong>ราชพฤกษ์ สลีอ่อน</strong>
        </div>
      </header>

      <!-- รายการสถานที่ -->
      <div class="content">
        <ul class="place-list">
          <li class="place-item" style="--delay: 0.1s">
            <div class="icon-wrap temple">
              <span class="icon">🛕</span>
            </div>
            <div class="place-info">
              <div class="place-title-row">
                <h3>วัดภูมินทร์</h3>
                <span class="tag">วัฒนธรรม</span>
              </div>
              <p>ชมจิตรกรรมฝาผนังปู่ม่านย่าม่านอันเลื่องชื่อ</p>
            </div>
            <span class="arrow">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M5 12h14M13 5l7 7-7 7"/>
              </svg>
            </span>
          </li>

          <li class="place-item" style="--delay: 0.2s">
            <div class="icon-wrap nature">
              <span class="icon">🌌</span>
            </div>
            <div class="place-info">
              <div class="place-title-row">
                <h3>ดอยเสมอดาว</h3>
                <span class="tag">ธรรมชาติ</span>
              </div>
              <p>จุดชมทะเลหมอก พระอาทิตย์ขึ้น และหมู่ดาว</p>
            </div>
            <span class="arrow">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M5 12h14M13 5l7 7-7 7"/>
              </svg>
            </span>
          </li>

          <li class="place-item" style="--delay: 0.3s">
            <div class="icon-wrap local">
              <span class="icon">🧂</span>
            </div>
            <div class="place-info">
              <div class="place-title-row">
                <h3>บ่อเกลือ</h3>
                <span class="tag">วิถีชุมชน</span>
              </div>
              <p>สัมผัสวิถีการต้มเกลือสินเธาว์ภูเขาโบราณ</p>
            </div>
            <span class="arrow">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M5 12h14M13 5l7 7-7 7"/>
              </svg>
            </span>
          </li>
        </ul>
      </div>
    </div>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap');

.nan-container {
  position: relative;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 28px 20px;
  font-family: 'Prompt', sans-serif;
  background: radial-gradient(circle at top left, #dceee4 0%, #f4efe6 45%, #e5ebe8 100%);
  overflow: hidden;
}

/* วงแสงเบลอตกแต่งพื้นหลัง */
.bg-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(70px);
  opacity: 0.55;
  pointer-events: none;
  z-index: 0;
}

.orb-1 {
  width: 340px;
  height: 340px;
  background: #74c69d;
  top: -80px;
  left: -80px;
}

.orb-2 {
  width: 380px;
  height: 380px;
  background: #e9c46a;
  bottom: -100px;
  right: -80px;
  opacity: 0.35;
}

/* การ์ดหลัก */
.card {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 480px;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(16px);
  border-radius: 28px;
  overflow: hidden;
  box-shadow:
    0 24px 60px rgba(20, 54, 39, 0.14),
    0 4px 12px rgba(20, 54, 39, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.8);
  animation: fadeInUp 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

/* ส่วนหัว */
.header {
  position: relative;
  text-align: center;
  padding: 36px 28px 32px;
  background: linear-gradient(145deg, #163a2b 0%, #245c43 60%, #2d6a4f 100%);
  color: #ffffff;
  overflow: hidden;
}

.header-pattern {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(233, 196, 106, 0.16) 1.5px, transparent 1.5px);
  background-size: 22px 22px;
  pointer-events: none;
}

.badge {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 14px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 1.4px;
  color: #f4d58d;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(244, 213, 141, 0.35);
  border-radius: 999px;
  margin-bottom: 14px;
  backdrop-filter: blur(4px);
}

.dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #f4d58d;
  box-shadow: 0 0 8px #f4d58d;
}

.title {
  position: relative;
  margin: 0 0 6px;
  font-size: 29px;
  font-weight: 700;
  letter-spacing: 0.2px;
  color: #ffffff;
}

.subtitle {
  position: relative;
  margin: 0 0 18px;
  font-size: 13.5px;
  font-weight: 300;
  color: rgba(232, 243, 238, 0.85);
}

.author-pill {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 16px;
  font-size: 12.5px;
  color: #e8f3ee;
  background: rgba(0, 0, 0, 0.18);
  border-radius: 999px;
}

.author-pill strong {
  font-weight: 600;
  color: #f4d58d;
}

/* ส่วนเนื้อหา */
.content {
  padding: 24px 22px 26px;
}

.place-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.place-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px 16px;
  background: #f8fbf9;
  border: 1px solid #e4ede8;
  border-radius: 18px;
  cursor: pointer;
  transition: all 0.28s cubic-bezier(0.22, 1, 0.36, 1);
  animation: fadeInUp 0.55s cubic-bezier(0.16, 1, 0.3, 1) backwards;
  animation-delay: var(--delay);
}

.place-item:hover {
  transform: translateY(-4px);
  background: #ffffff;
  border-color: #52b788;
  box-shadow: 0 14px 28px rgba(27, 67, 50, 0.12);
}

.place-item:active {
  transform: translateY(-1px) scale(0.99);
}

/* ไอคอนแต่ละประเภท */
.icon-wrap {
  width: 54px;
  height: 54px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 16px;
  flex-shrink: 0;
  transition: transform 0.28s ease;
}

.place-item:hover .icon-wrap {
  transform: scale(1.08) rotate(-3deg);
}

.icon-wrap.temple {
  background: linear-gradient(135deg, #fff3d6, #ffe5a3);
}

.icon-wrap.nature {
  background: linear-gradient(135deg, #e0f2fe, #bae6fd);
}

.icon-wrap.local {
  background: linear-gradient(135deg, #e8f5e9, #c8e6c9);
}

.icon {
  font-size: 26px;
  line-height: 1;
}

/* ข้อความสถานที่ */
.place-info {
  flex: 1;
  min-width: 0;
}

.place-title-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 3px;
}

.place-info h3 {
  margin: 0;
  font-size: 17.5px;
  font-weight: 600;
  color: #163a2b;
}

.tag {
  font-size: 10.5px;
  font-weight: 500;
  color: #2d6a4f;
  background: #e6f4ec;
  padding: 2px 8px;
  border-radius: 999px;
}

.place-info p {
  margin: 0;
  font-size: 12.8px;
  line-height: 1.45;
  color: #5b6d64;
}

/* ลูกศร SVG */
.arrow {
  width: 34px;
  height: 34px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  color: #52b788;
  background: #edf7f1;
  flex-shrink: 0;
  transition: all 0.28s ease;
}

.place-item:hover .arrow {
  background: #2d6a4f;
  color: #ffffff;
  transform: translateX(4px);
}

/* แอนิเมชันตอนเปิดหน้า */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* รองรับหน้าจอมือถือเล็ก */
@media (max-width: 420px) {
  .header {
    padding: 28px 20px 26px;
  }
  .title {
    font-size: 25px;
  }
  .content {
    padding: 18px 16px 22px;
  }
}
</style>