<script setup>
import { ref } from 'vue'

const showPopup = ref(false)

const openPopup = () => {
  showPopup.value = true
}

const closePopup = () => {
  showPopup.value = false
}
</script>

<template>
  <div class="min-h-screen bg-black flex flex-col items-center justify-center text-white relative">
    <!-- Phong thư -->
    <img
      src="/images/phongthu-removebg-preview.png"
      alt="Phong thư"
      class="w-90 h-auto mb-1"
      @click="openPopup"
      style="cursor: pointer;"
    />

    <!-- Nút mở -->
    <button
      @click="openPopup"
      class="bg-pink-400 text-black font-semibold px-4 py-2 rounded"
    >
    Bấm vào đây nhé
    </button>

    <!-- Popup -->
    <div
      v-if="showPopup"
      class="fixed inset-0 bg-black bg-opacity-60 flex items-center justify-center z-50"
    >
      <div class="relative bg-white p-6 rounded-2xl shadow-xl max-w-md w-full text-black">
        <!-- Nút đóng -->
        <button
          @click="closePopup"
          class="absolute top-2 right-2 text-gray-600 hover:text-red-600 text-2xl"
        >
          &times;
        </button>

        <!-- Nội dung thiệp -->
        <div class="text-center text-4xl font-semibold mb-4">
          Kính gửi hdqt của Hạnh Ngân
        </div>

        <div class="flex gap-4">
          <!-- Ảnh trái -->
          <img src="public/images/heart.png" alt="Heart" class="w-1/2" />

          <!-- Lời chúc -->
          <div class="text-sm italic leading-relaxed">
            <p>Tôi tên là Ngọc Khải </p>
            <p>Tôi làm đơn này với nhu cầu mong muốn đi date cùng với Hạnh Ngân</p>
            <p>Lịch trình như sau:</p>
              <ul>
                <li>Thời gian: 20h00</li>
                <li>Địa điểm: Quán cafe ở ngõ 68 Cầu Giấy</li>
                <li>Thời gian: 22h00</li>
                <li>Địa điểm: Đi lượn Hồ Tây</li>
                <li>Thời Gian: 23h00</li>
                <li>Địa điểm: Đi chụp ptb</li>
                <li>23h30 tôi sẽ đưa Ngân về</li>
                <li>Kính mong Hội đồng quản trị xem xét đơn này</li>
              </ul>
            <img src="public/images/mewmew.gif" alt="mew" class="w-15 mt-2 ml-auto" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
