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
          <img :src="place.image" :alt="place.name" />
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
    description: 'ชมภาพจิตรกรรมฝาผนัง "ปู่ม่านย่าม่าน" กระซิบรักบันลือโลก และพระอุโบสถจตุรมุขสุดงดงามกลางเมืองน่าน',
    image: 'https://images.unsplash.com/photo-1598971861713-54ad16a7e72e?auto=format&fit=crop&w=800&q=80'
  },
  {
    id: 2,
    name: 'ดอยเสมอดาว',
    icon: '⭐',
    tag: 'ธรรมชาติ',
    description: 'จุดชมทะเลหมอก พระอาทิตย์ขึ้น-ตก และดูดาวตอนกลางคืนแบบพาโนรามาที่อุทยานแห่งชาติศรีน่าน',
    image: 'https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?auto=format&fit=crop&w=800&q=80'
  },
  {
    id: 3,
    name: 'บ่อเกลือ',
    icon: '🧂',
    tag: 'วิถีชุมชน',
    description: 'แวะชมบ่อเกลือสินเธาว์บนภูเขาแห่งเดียวในโลก สัมผัสอากาศเย็นสบายและวิวหมู่บ้านกลางหุบเขา',
    image: 'https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=800&q=80'
  }
]
</script>

<style scoped>
/* นำเข้าฟอนต์ภาษาไทยน่ารักๆ (Mali) */
@import url('https://fonts.googleapis.com/css2?family=Mali:wght@400;600;700&display=swap');

</style>