<script setup>
import PlaceCard from './components/PlaceCard.vue'
</script>

<template>
    <div class="page-wrapper">
        <main class="card">
            <div class="header">
                <span class="badge">Nan Travel Guide 🌿</span>
                <h1>ที่เที่ยวในจังหวัดน่าน</h1>
                <p class="author">จัดทำโดย ชื่อ-นามสกุล</p>
            </div>

            <ul class="place-list">
                <li class="place-item">
                    <span class="icon">🛕</span>
                    <span class="name">วัดภูมินทร์</span>
                </li>
                <li class="place-item">
                    <span class="icon">⭐</span>
                    <span class="name">ดอยเสมอดาว</span>
                </li>
                <li class="place-item">
                    <span class="icon">🧂</span>
                    <span class="name">บ่อเกลือ</span>
                </li>
            </ul>

            <!-- ส่วนแสดงผลของคอมโพเนนต์ PlaceCard -->
            <div class="place-card-wrapper">
                <PlaceCard />
            </div>
        </main>
    </div>
</template>

<style scoped>
/* พื้นหลังโทนสีครีม-เขียวนุ่มๆ */
.page-wrapper {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: #f4f7f4;
    padding: 20px;
    font-family: 'Prompt', 'Kanit', sans-serif;
}

/* การ์ดหลัก */
.card {
    background-color: #ffffff;
    width: 100%;
    max-width: 440px;
    padding: 36px 28px;
    border-radius: 24px;
    box-shadow: 0 10px 25px rgba(74, 112, 86, 0.08);
    text-align: center;
    border: 2px solid #e6eee8;
}

/* ป้ายเล็กๆ ด้านบน */
.badge {
    display: inline-block;
    background-color: #e8f3ec;
    color: #4a7c59;
    font-size: 0.85rem;
    font-weight: 500;
    padding: 6px 14px;
    border-radius: 99px;
    margin-bottom: 12px;
}

h1 {
    color: #2f4f3e;
    font-size: 1.6rem;
    margin: 0 0 8px 0;
    font-weight: 600;
}

.author {
    color: #7c8b82;
    font-size: 0.95rem;
    margin: 0 0 28px 0;
}

/* รายการสถานที่ */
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
    gap: 12px;
    background-color: #f9fbf9;
    border: 1px solid #e3ece5;
    padding: 14px 20px;
    border-radius: 16px;
    color: #3a5a47;
    font-size: 1.1rem;
    font-weight: 500;
    transition: transform 0.2s ease, box-shadow 0.2s ease, background-color 0.2s ease;
    cursor: default;
}

/* เอฟเฟกต์เบาๆ เวลาเอาเมาส์ไปชี้ */
.place-item:hover {
    transform: translateY(-2px);
    background-color: #f0f7f2;
    box-shadow: 0 4px 12px rgba(74, 124, 89, 0.1);
}

.icon {
    font-size: 1.3rem;
}

/* เว้นระยะและคั่นเส้นประเบาๆ ก่อนถึง PlaceCard */
.place-card-wrapper {
    margin-top: 24px;
    padding-top: 24px;
    border-top: 2px dashed #e6eee8;
}
</style>