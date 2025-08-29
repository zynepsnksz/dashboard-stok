# Stok Takip Otomasyonu

## Proje Hakkında

Bu proje, bir stok takip ve kullanıcı yönetimi otomasyon sistemidir. Ürünleri kategorilere ayırabilir, stok miktarlarını yönetebilir, fiyatları belirleyebilir ve farklı yetkilere sahip kullanıcıları yönetebilirsiniz. Admin paneli aracılığıyla ürün ve kullanıcı listeleme, ekleme, düzenleme ve silme işlemleri yapılabilir.

## Kurulum

Projeyi yerel geliştirme ortamınızda çalıştırmak için aşağıdaki adımları izleyin.

### Ön Gereksinimler

Projeyi çalıştırmak için aşağıdaki yazılımların sisteminizde kurulu olması gerekmektedir:

- PHP >= 8.1
- Composer
- Node.js ve npm
- MySQL veya MariaDB gibi bir veritabanı sistemi
- Git

### Adımlar

1.  **Projeyi İndirin:**

2.  **Composer Bağımlılıklarını Kurun:**

    ```bash
    composer install
    ```

3.  **npm Bağımlılıklarını Kurun:**

    ```bash
    npm install
    ```
4.  **Storage Bağlantısını Oluşturun:**

    Yüklenen dosyaların (örneğin ürün görselleri) genel erişime açık olması için storage klasörüne sembolik link oluşturun.

    ```bash
    php artisan storage:link
    ```

5. **Frontend Varlıklarını Derleyin:**

    CSS ve JavaScript dosyalarını derlemek için Vite'ı çalıştırın.

    ```bash
    npm run dev
    # veya üretim için
    # npm run build
    ```
    >(Not: `npm run dev` komutu geliştirme sırasında aktif kalmalı ve ön uç değişikliklerinizi otomatik olarak algılayıp yenilemelidir.)

## Projeyi Çalıştırma

Tüm kurulum adımlarını tamamladıktan sonra projeyi çalıştırmak için Laravel'in dahili sunucusunu kullanabilirsiniz:

```bash
php artisan serve
```

Ardından tarayıcınızda genellikle `http://127.0.0.1:8000` adresinden projeye erişebilirsiniz.

`npm run dev` komutunun ayrı bir terminal penceresinde çalışmaya devam ettiğinden emin olun.

## Kullanıcılar (Varsayılan)

Eğer `db:seed` komutunu çalıştırdıysanız, varsayılan kullanıcılar oluşturulmuş olabilir. Genellikle bir admin kullanıcısı bulunur:

- **Email:** `admin@example.com` (veya seeder dosyasında belirtilen başka bir adres)
- **Şifre:** `password` (veya seeder dosyasında belirtilen başka bir şifre)

Seeder dosyanızı kontrol ederek varsayılan kullanıcı bilgilerini teyit edebilirsiniz.

## Yapılandırma (Ek)

- **E-posta Ayarları:** Şifre sıfırlama gibi e-posta gönderme işlevlerinin çalışması için `.env` dosyasındaki mail ayarlarını (MAIL_MAILER, MAIL_HOST, MAIL_PORT, MAIL_USERNAME, MAIL_PASSWORD, MAIL_ENCRYPTION, MAIL_FROM_ADDRESS, MAIL_FROM_NAME) yapılandırmanız gerekebilir.


