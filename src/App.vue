<script setup>
import PlaceCard from './components/PlaceCard.vue'
</script>

<template>
  <main class="nan-container">
    <div class="card">
      <header class="header">
        <span class="badge">🌿 NAN, THAILAND</span>
        <h1 class="title">ที่เที่ยวในจังหวัดน่าน</h1>
        <p class="author">จัดทำโดย ราชพฤกษ์ สลีอ่อน</p>
      </header>

      <ul class="place-list">
        <li class="place-item">
          <span class="icon">🛕</span>
          <div class="place-info">
            <h3>วัดภูมินทร์</h3>
            <p>ชมจิตรกรรมฝาผนังปู่ม่านย่าม่านอันเลื่องชื่อ</p>
          </div>
          <span class="arrow">→</span>
        </li>

        <li class="place-item">
          <span class="icon">🌌</span>
          <div class="place-info">
            <h3>ดอยเสมอดาว</h3>
            <p>จุดชมทะเลหมอก พระอาทิตย์ขึ้น และหมู่ดาว</p>
          </div>
          <span class="arrow">→</span>
        </li>

        <li class="place-item">
          <span class="icon">🧂</span>
          <div class="place-info">
            <h3>บ่อเกลือ</h3>
            <p>สัมผัสวิถีการต้มเกลือสินเธาว์ภูเขาโบราณ</p>
          </div>
          <span class="arrow">→</span>
        </li>
      </ul>

      <div class="place-card-wrapper">
        <PlaceCard />
      </div>
    </div>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap');

.nan-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 24px;
  font-family: 'Prompt', sans-serif;
  background: linear-gradient(135deg, #e8f3ee 0%, #f5f0e6 100%);
}

.card {
  width: 100%;
  max-width: 480px;
  background: #ffffff;
  border-radius: 24px;
  padding: 36px 28px;
  box-shadow: 0 20px 40px rgba(27, 67, 50, 0.1);
  border: 1px solid rgba(45, 106, 79, 0.08);
}

.header {
  text-align: center;
  margin-bottom: 28px;
}

.badge {
  display: inline-block;
  padding: 6px 14px;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 1px;
  color: #2d6a4f;
  background: #e9f5ef;
  border-radius: 999px;
  margin-bottom: 12px;
}

.title {
  margin: 0 0 8px;
  font-size: 28px;
  font-weight: 700;
  color: #1b4332;
}

.author {
  margin: 0;
  font-size: 14px;
  color: #6c757d;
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
  gap: 16px;
  padding: 16px 18px;
  background: #f8faf9;
  border: 1px solid #e6eee9;
  border-radius: 16px;
  cursor: pointer;
  transition: all 0.25s ease;
}

.place-item:hover {
  transform: translateY(-3px);
  background: #ffffff;
  border-color: #52b788;
  box-shadow: 0 10px 20px rgba(45, 106, 79, 0.12);
}

.icon {
  font-size: 28px;
  width: 52px;
  height: 52px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #ffffff;
  border-radius: 14px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
  flex-shrink: 0;
}

.place-info {
  flex: 1;
}

.place-info h3 {
  margin: 0 0 2px;
  font-size: 18px;
  font-weight: 600;
  color: #1b4332;
}

.place-info p {
  margin: 0;
  font-size: 13px;
  color: #5c6b64;
}

.arrow {
  font-size: 18px;
  color: #52b788;
  transition: transform 0.25s ease; 
}

.place-item:hover .arrow {
  transform: translateX(4px);
}

.place-card-wrapper {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px dashed #d8e5de;
}
</style>