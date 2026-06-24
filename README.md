# Aliel Gift — Zərif Bujuteriya

Tam serverless, tək fayllı bujuteriya kataloqu və yüngül POS/Mühasibat paneli.

## Xüsusiyyətlər

- 🛍 **Müştəri kataloqu** — kateqoriya filtri, axtarış, stok statusu
- 🛒 **Səbət sistemi** — Instagram üzərindən sifariş üçün yönləndirmə
- 🔐 **Gizli Admin Panel** — yalnız sizin bildiyiniz klaviatura kombinasiyası ilə açılır
- 📊 **Maliyyə hesabatı** — gəlir/xərc/mənfəət statistikası
- 📦 **İnventar idarəetməsi** — məhsul əlavə et, sil, redaktə et, CSV import
- 💾 **Yerli yaddaş (localStorage)** — bütün məlumat brauzerinizdə saxlanılır, heç bir serverə göndərilmir
- 📤 **Eksport/İmport** — JSON ilə məlumatlarınızı yedəkləyin
- 🚀 **Anti-Gravity Mode** — məhsullar ekranda süzür

## Təhlükəsizlik

- **Heç bir backend yoxdur** — məlumatlarınız yalnız öz brauzerinizdə qalır
- **Gizli giriş** — Admin panel xüsusi klaviatura kombinasiyası ilə açılır, heç bir düymə görünmür
- **Şifrə qorunması** — 5 uğursuz cəhddən sonra 30 saniyə bloklanma
- **Sessiya vaxtı** — 5 dəqiqə hərəkətsizlikdən sonra panel avtomatik bağlanır
- **Escape düyməsi** — paneli dərhal bağlayır
- **Məlumatlarınız heç vaxt** üçüncü tərəflərə göndərilmir

## GitHub Pages-də Yayımlama

### 1. Repository yaradın

```bash
# Yerli qovluqda git repository yaradın
cd C:\Users\user\Desktop\ALİELGİFT
git init
git add .
git commit -m "İlk versiya"
```

### 2. GitHub-da repository yaradın

- [github.com](https://github.com) saytına daxil olun
- Yeni repository yaradın (məsələn `alielgift`)
- Repository-ni **Public** yox, **Private** olaraq yaradın (məxfilik üçün)

### 3. Kodu GitHub-a göndərin

```bash
git remote add origin https://github.com/ISTIFADECI_ADINIZ/alielgift.git
git branch -M main
git push -u origin main
```

### 4. GitHub Pages-i aktivləşdirin

- Repository səhifəsinə gedin: **Settings → Pages**
- **Source** bölməsində **Deploy from a branch** seçin
- **Branch** olaraq `main` və qovluq olaraq `/ (root)` seçin
- **Save** düyməsini basın
- Bir neçə dəqiqə sonra saytınız `https://ISTIFADECI_ADINIZ.github.io/alielgift/` ünvanında aktiv olacaq

### 5. Vacib: Məlumatlarınızı qoruyun

- Repository **Private** olmalıdır (şəkillər və məlumatlar üçün)
- `localStorage` məlumatları yalnız sizin brauzerinizdə qalır, GitHub-a göndərilmir
- İlk dəfə işə saldıqdan sonra Admin Panelə girib şifrəni dəyişin
- Məlumatlarınızı mütəmadi olaraq **Export Data** ilə yedəkləyin

### 6. Şəkillər

Bütün məhsul şəkilləri `SVG/` qovluğundadır və repository-ə daxildir. Əlavə şəkil yükləmək üçün Admin Panel → İnventar → məhsulun yanındakı şəkil düyməsindən istifadə edin (base64 formatında localStorage-da saxlanılır).

## İlk İşə Salma

1. `index.html` faylını brauzerdə açın
2. Müştəri kataloqunu görəcəksiniz
3. Admin Panelə giriş üçün klaviaturada **a-d-m-i-n** yazın
4. Susmaya görə şifrə: `admin123` (dərhal dəyişin!)
5. Ayarlar → **Export Data** ilə ilkin yedəkləmə aparın

## Texniki Qeydlər

- **Tailwind CSS** (CDN), **Lucide Icons** (CDN), **Google Fonts** istifadə edilir
- İnternet bağlantısı tələb olunur (CDN yükləmələri üçün)
- Bütün məntiq tək HTML faylındadır
- Məlumatlar `localStorage`-də saxlanılır
- Məhsul şəkilləri ya base64 (localStorage), ya da xarici yol ilə göstərilir

## Lisenziya

Bütün hüquqlar qorunur. Aliel Gift © 2026
