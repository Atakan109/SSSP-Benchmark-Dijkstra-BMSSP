# Single-Source Shortest Path (SSSP) Algorithms Comparison

##  Proje Hakkında
Bu çalışmada, klasik algoritmaların yanı sıra literatüre yeni giren (STOC 2025) **BMSSP (Bounded Multi-Source Shortest Path)** algoritmasını da içerecek şekilde bir benchmark ortamı oluşturulmuştur. Tüm algoritmalar **Compressed Sparse Row (CSR)** yapısı kullanılarak sıfırdan yazılmıştır.

### Uygulanan Algoritmalar:
1.  **Dijkstra (Binary Heap):** Standart textbook versiyonu.
2.  **Bellman-Ford (Classic & SPFA):** Negatif ağırlık kontrolü ve kuyruk tabanlı optimizasyon.
3.  **BMSSP (Duan-Mao'25):** Dijkstra'nın $O(m + n \log n)$ bariyerini teorik olarak kıran en güncel yaklaşım.

## Sistem Özellikleri (Test Ortamı)
Benchmark testleri aşağıdaki donanıma sahip bir laptop üzerinde gerçekleştirilmiştir:
* **İşlemci:** 12th Gen Intel(R) Core(TM) i5-12450HX (2.40 GHz)
* **RAM:** 24.0 GB
* **GPU:** NVIDIA GeForce RTX 4050
* **Derleyici:** g++ -O3 -std=c++17

## Özet Bulgular
* **Pratik Performans:** Dijkstra, düşük sabit katsayıları sayesinde günlük kullanımda (özellikle yol ağlarında) hala en hızlı seçenek olmaya devam ediyor.
* **Bellek Kullanımı:** BMSSP algoritması, rekürsif yapısı sayesinde özellikle çok büyük graflarda Dijkstra'ya göre ciddi bir bellek avantajı (Peak Resident Memory) sağlıyor.
* **SPFA Paradoksu:** Rastgele graflarda çok hızlıyken, yol ağları (road networks) gibi yüksek çaplı (diameter) yapılarda Dijkstra'dan ~25 kat daha yavaş kalabiliyor.

