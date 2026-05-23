<template>

  //RANCANGAN TAMPILAN DASHBOARD TAMPILAN


  <ion-page class="executive-theme">
    <ion-header class="ion-no-border header-divider">
      <ion-toolbar class="white-toolbar">
        <ion-title class="executive-title">Sistem Pemantauan Cuaca</ion-title>
        <ion-buttons slot="end">
          <div class="profile-frame">
            <img src="/jakarta.png" alt="Wilayah Jakarta" />
          </div>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    //MEMBUAT TAMPILAN LOADING
    <ion-content :fullscreen="true" class="gray-content">
      <div v-if="sedangMemuat" class="loading-container">
        <ion-spinner name="crescent" color="dark"></ion-spinner>
        <span class="loading-text">Mengunduh data metrik...</span>
      </div>

      <div v-else-if="terjadiGalat" class="error-container">
        <div class="error-card">
          <h4>Gagal Sinkronisasi</h4>
          <p>
            Terjadi kendala saat menghubungkan ke API online. Periksa akses
            internet.
          </p>
        </div>
      </div>

      <div v-else class="main-report-body">
        <div class="report-card summary-card jakarta-background">
          <div class="badge-lokasi">METRIKA REGIONAL</div>
          <h2 class="lokasi-teks">Provinsi DKI Jakarta</h2>
          <p class="waktu-teks">
            {{ formatTanggalPanjang(ringkasanSaatIni.waktu) }}
          </p>

          <div class="metrik-suhu-wrapper">
            <h1 class="angka-suhu-besar">
              {{ ringkasanSaatIni.suhu.toFixed(1) }}
            </h1>
            <span class="simbol-derajat">°C</span>
          </div>

          <div class="indikator-status">
            <span
              class="titik-status"
              :style="{
                backgroundColor: dapatkanAksenKategori(ringkasanSaatIni.suhu)
                  .warna,
              }"
            ></span>
            <span class="teks-status">{{
              dapatkanAksenKategori(ringkasanSaatIni.suhu).label
            }}</span>
          </div>
        </div>

        <div class="report-card">
          <h3 class="judul-seksi">TREN FLUKTUASI SUHU PER JAM</h3>
          <div class="chart-box">
            <Bar :data="strukturDataGrafik" :options="konfigurasiGrafik" />
          </div>
        </div>

        <div class="report-card">
          <h3 class="judul-seksi">LOG DATA SUHU (TIME & TEMPERATURE_2M)</h3>
          <div class="log-stream">
            <div
              v-for="(log, indeks) in daftarPrakiraan"
              :key="indeks"
              class="log-row"
            >
              <div class="log-time-col">
                <span class="jam-teks">{{ formatJamMenit(log.waktu) }}</span>
                <span class="tgl-teks">Hari ini</span>
              </div>
              <div
                class="log-value-col"
                :style="{ color: dapatkanAksenKategori(log.suhu).warna }"
              >
                {{ log.suhu.toFixed(1) }}°C
              </div>
            </div>
          </div>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonButtons,
  IonSpinner,
} from "@ionic/vue";
import axios from "axios";
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  BarElement,
  Title,
  Tooltip,
  Legend,
} from "chart.js";
import { Bar } from "vue-chartjs";

// Registrasi modul Chart.js
ChartJS.register(
  CategoryScale,
  LinearScale,
  BarElement,
  Title,
  Tooltip,
  Legend,
);

// Deklarasi State
const sedangMemuat = ref(true);
const terjadiGalat = ref(false);
const daftarPrakiraan = ref([]);
const ringkasanSaatIni = ref({ waktu: "", suhu: 0 });
const datasetGrafik = ref({});

const urlEndpoint =
  "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

// Logika Bisnis Kategorisasi Data
const dapatkanAksenKategori = (nilaiSuhu) => {
  if (nilaiSuhu > 30) return { label: "Kondisi Hangat", warna: "#f43f5e" }; // Rose 500 profesional
  if (nilaiSuhu > 25) return { label: "Kondisi Optimal", warna: "#f97316" }; // Orange 500 korporat
  return { label: "Kondisi Sejuk", warna: "#14b8a6" }; // Teal 500
};

// Pengambilan Data API
const ambilDataMeteorologi = async () => {
  sedangMemuat.value = true;
  terjadiGalat.value = false;

  try {
    const dataResponse = await axios.get(urlEndpoint);
    const arrayWaktu = dataResponse.data.hourly.time;
    const arraySuhu = dataResponse.data.hourly.temperature_2m;

    // Set ringkasan data indeks pertama
    ringkasanSaatIni.value = { waktu: arrayWaktu[0], suhu: arraySuhu[0] };

    // Set Struktur Data untuk Grafik Batang Profesional
    datasetGrafik.value = {
      labels: arrayWaktu.slice(0, 24).map((w) =>
        new Date(w).toLocaleTimeString([], {
          hour: "2-digit",
          minute: "2-digit",
        }),
      ),
      datasets: [
        {
          label: "Derajat Celcius",
          backgroundColor: "#0f172a", // Slate 900 Gelap
          borderRadius: 4,
          barPercentage: 0.6,
          data: arraySuhu.slice(0, 24),
        },
      ],
    };

    // Mapping gabungan untuk feed log detail
    daftarPrakiraan.value = arrayWaktu
      .map((w, i) => ({
        waktu: w,
        suhu: arraySuhu[i],
      }))
      .slice(0, 24);
  } catch (kesalahan) {
    console.error(kesalahan);
    terjadiGalat.value = true;
  } finally {
    sedangMemuat.value = false;
  }
};

onMounted(() => {
  ambilDataMeteorologi();
});

const strukturDataGrafik = computed(() => datasetGrafik.value);

// Konfigurasi Chart Clean & High Contrast
const konfigurasiGrafik = {
  responsive: true,
  maintainAspectRatio: false,
  scales: {
    y: {
      grid: { color: "#f1f5f9" },
      ticks: { color: "#64748b", font: { size: 11 } },
    },
    x: {
      grid: { display: false },
      ticks: { color: "#64748b", font: { size: 11 }, maxTicksLimit: 6 },
    },
  },
  plugins: {
    legend: { display: false },
  },
};

// Formatter Utilitas
const formatJamMenit = (isoString) => {
  return new Date(isoString).toLocaleTimeString([], {
    hour: "2-digit",
    minute: "2-digit",
  });
};

const formatTanggalPanjang = (isoString) => {
  if (!isoString) return "";
  return new Date(isoString).toLocaleDateString("id-ID", {
    weekday: "long",
    day: "numeric",
    month: "long",
    year: "numeric",
  });
};
</script>

<style scoped>
/* Desain Tema Utama: Bersih, Terang, Korporat */
.executive-theme {
  --background: #f8fafc;
}

.white-toolbar {
  --background: #ffffff;
  --color: #0f172a;
  padding: 6px 0;
}

.header-divider {
  border-bottom: 1px solid #e2e8f0;
}

.executive-title {
  font-weight: 700;
  font-size: 1.1rem;
  color: #0f172a;
  letter-spacing: -0.3px;
}

.profile-frame {
  width: 36px;
  height: 36px;
  border-radius: 6px;
  overflow: hidden;
  margin-right: 16px;
  border: 1px solid #cbd5e1;
}

.profile-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Penataan Layout Grid Dashboard */
.main-report-body {
  padding: 16px;
  background-color: #f8fafc;
}

/* Desain Dasar Kartu Laporan (White Paper style) */
.report-card {
  background: #ffffff;
  border-radius: 10px;
  padding: 18px;
  margin-bottom: 16px;
  border: 1px solid #e2e8f0;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05);
}

.judul-seksi {
  font-size: 0.75rem;
  font-weight: 700;
  color: #64748b;
  margin-bottom: 14px;
  letter-spacing: 0.5px;
}

/* BLOK 1: Summary Card dengan Latar Belakang Gambar (Pembaruan CSS) */
.jakarta-background {
  /* Jalur gambar Statis dari folder public. Gradien gelap di atas untuk kontras */
  background-image:
    linear-gradient(to right, rgba(15, 23, 42, 0.9) 30%, rgba(15, 23, 42, 0.6)),
    url("/bg-jakarta.jpeg");
  background-size: cover;
  background-position: center; /* Sesuaikan posisi gambar lanskap */
  color: white; /* Mengubah warna teks default menjadi putih */
  border-color: #334155; /* Perbarui warna border agar serasi */
}

/* Sesuaikan warna teks khusus agar kontras dengan latar belakang gelap di dalam .jakarta-background */
.jakarta-background .lokasi-teks {
  color: #ffffff; /* Putih murni */
}

.jakarta-background .waktu-teks {
  color: #cbd5e1; /* Slate medium terang */
}

.jakarta-background .angka-suhu-besar {
  color: #ffffff; /* Putih murni */
}

.jakarta-background .simbol-derajat {
  color: #94a3b8; /* Slate medium medium */
}

.jakarta-background .teks-status {
  color: #e2e8f0; /* Slate sangat terang */
}

.badge-lokasi {
  display: inline-block;
  background: #f1f5f9;
  color: #334155;
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.5px;
}

.lokasi-teks {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 10px 0 2px 0;
}

.waktu-teks {
  font-size: 0.8rem;
  margin: 0;
}

.metrik-suhu-wrapper {
  margin: 16px 0 8px 0;
  display: flex;
  align-items: flex-start;
}

.angka-suhu-besar {
  font-size: 3.8rem;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -1px;
}

.simbol-derajat {
  font-size: 1.5rem;
  font-weight: 600;
  margin-top: 4px;
  margin-left: 2px; 
}

.indikator-status {
  display: flex;
  align-items: center;
  margin-top: 12px;
}

.titik-status {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  margin-right: 6px;
}

.teks-status {
  font-size: 0.8rem;
  font-weight: 600;
}

/* BLOK 2: Grafik Box */
.chart-box {
  height: 200px;
}

/* BLOK 3: Feed List Data Akuntansi */
.log-stream {
  display: flex;
  flex-direction: column;
}

.log-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 0;
  border-bottom: 1px solid #f1f5f9;
}

.log-row:last-child {
  border-bottom: none;
}

.log-time-col {
  display: flex;
  flex-direction: column;
}

.jam-teks {
  font-size: 0.9rem;
  font-weight: 600;
  color: #0f172a;
}

.tgl-teks {
  font-size: 0.75rem;
  color: #94a3b8;
}

.log-value-col {
  font-size: 1.05rem;
  font-weight: 700;
}

/* State Loader & Error Handling */
.loading-container,
.error-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 75vh;
}

.loading-text {
  margin-top: 10px;
  color: #64748b;
  font-size: 0.85rem;
}

.error-card {
  background: #fef2f2;
  border: 1px solid #fee2e2;
  padding: 16px;
  border-radius: 8px;
  text-align: center;
  max-width: 80%;
}

.error-card h4 {
  color: #991b1b;
  margin: 0 0 6px 0;
  font-weight: 700;
}

.error-card p {
  color: #7f1d1d;
  font-size: 0.8rem;
  margin: 0;
}
</style>
