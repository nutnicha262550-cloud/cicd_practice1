<template>
  <main class="nan-container">
    <!-- ส่วนหัวของหน้าเว็บ -->
    <header class="hero-header">
      <div class="badge">✨ เที่ยวน่านสไตล์น่ารัก</div>
      <h1>ที่เที่ยวในจังหวัดน่าน</h1>
      <p class="author">จัดทำโดย ณัฐณิชา สุทธการ</p>
      <p class="subtitle">รวมพิกัดชิลๆ สัมผัสธรรมชาติและวัฒนธรรมล้านนาเมืองน่าน 🍃</p>
    </header>

    <!-- รายการสถานที่ท่องเที่ยวแบบการ์ด -->
    <ul class="places-grid">
      <li class="place-card" v-for="place in places" :key="place.id">
        <div class="image-wrapper">
          <img :src="place.image" :alt="place.name" loading="lazy" />
          <span class="tag">{{ place.tag }}</span>
        </div>
        <div class="card-content">
          <h2>{{ place.icon }} {{ place.name }}</h2>
          <p>{{ place.description }}</p>
        </div>
      </li>
    </ul>

    <!-- ส่วนท้าย -->
    <footer class="footer">
      <p>Made with 💚 for Nan Province</p>
    </footer>
  </main>
</template>

<script setup>
const places = [
  {
    id: 1,
    name: 'วัดภูมินทร์',
    icon: '🛕',
    tag: 'วัฒนธรรม',
    description:
      'ชมภาพจิตรกรรมฝาผนัง "ปู่ม่านย่าม่าน" กระซิบรักบันลือโลก และพระอุโบสถจตุรมุขสุดงดงามกลางเมืองน่าน',
    image:
      'https://images.unsplash.com/photo-1598971861713-54ad16a7e72e?auto=format&fit=crop&w=1200&h=750&fit=crop&q=80'
  },
  {
    id: 2,
    name: 'ดอยเสมอดาว',
    icon: '⭐',
    tag: 'ธรรมชาติ',
    description:
      'จุดชมทะเลหมอก พระอาทิตย์ขึ้น-ตก และดูดาวตอนกลางคืนแบบพาโนรามาที่อุทยานแห่งชาติศรีน่าน',
    image:
      'https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=1200&h=750&fit=crop&q=80'
  },
  {
    id: 3,
    name: 'บ่อเกลือ',
    icon: '🧂',
    tag: 'วิถีชุมชน',
    description:
      'แวะชมบ่อเกลือสินเธาว์บนภูเขาแห่งเดียวในโลก สัมผัสอากาศเย็นสบายและวิวหมู่บ้านกลางหุบเขา',
    image:
      'https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=1200&h=750&fit=crop&q=80'
  }
]
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Mali:wght@400;600;700&display=swap');
</style>

<style scoped>
.nan-container {
  font-family: 'Mali', 'Prompt', sans-serif;
  min-height: 100vh;
  padding: 40px 20px;
  background: linear-gradient(180deg, #fffaf2 0%, #eef7f0 100%);
  color: #3d4035;
  text-align: center;
  box-sizing: border-box;
}

/* ส่วนหัว */
.hero-header {
  max-width: 720px;
  margin: 0 auto 40px;
}

.badge {
  display: inline-block;
  background-color: #d8f3dc;
  color: #2d6a4f;
  padding: 6px 16px;
  border-radius: 50px;
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 12px;
}

h1 {
  font-size: clamp(1.8rem, 4vw, 2.4rem);
  color: #2d6a4f;
  margin: 8px 0;
}

.author {
  font-size: 1.05rem;
  font-weight: 600;
  color: #b07d62;
  background-color: #fff1e6;
  display: inline-block;
  padding: 6px 20px;
  border-radius: 20px;
  margin: 8px 0 12px;
  border: 2px dashed #ddb892;
}

.subtitle {
  color: #5c6b61;
  font-size: 1rem;
  margin-top: 4px;
}

/* จัดเรียงการ์ดให้สูงเท่ากันทุกแถว */
.places-grid {
  list-style: none;
  padding: 0;
  margin: 0 auto;
  max-width: 1120px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
  gap: 28px;
  align-items: stretch;
}

/* การ์ดแต่ละสถานที่ */
.place-card {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: #ffffff;
  border-radius: 24px;
  overflow: hidden;
  box-shadow: 0 10px 24px rgba(45, 106, 79, 0.1);
  border: 3px solid #f0ebe1;
  transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
  text-align: left;
}

.place-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 32px rgba(45, 106, 79, 0.18);
  border-color: #b7e4c7;
}

/* บังคับขนาดรูปภาพให้เท่ากันเป๊ะทุกการ์ด */
.image-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 10;
  flex-shrink: 0;
  overflow: hidden;
  background-color: #e9f2ec;
}

.image-wrapper img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.4s ease;
}

.place-card:hover .image-wrapper img {
  transform: scale(1.06);
}

.tag {
  position: absolute;
  top: 12px;
  right: 12px;
  background: rgba(255, 255, 255, 0.94);
  color: #2d6a4f;
  font-size: 0.8rem;
  font-weight: 700;
  padding: 4px 12px;
  border-radius: 20px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}

/* เนื้อหาในการ์ด */
.card-content {
  flex: 1;
  padding: 20px;
  display: flex;
  flex-direction: column;
}

.card-content h2 {
  font-size: 1.35rem;
  color: #1b4332;
  margin: 0 0 10px;
}

.card-content p {
  font-size: 0.95rem;
  line-height: 1.65;
  color: #555;
  margin: 0;
}

/* ส่วนท้าย */
.footer {
  margin-top: 48px;
  font-size: 0.9rem;
  color: #74857a;
}
</style>