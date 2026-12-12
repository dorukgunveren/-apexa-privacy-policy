# Apexa Connector (BETA) Gizlilik Politikası

**Son güncelleme:** 12 Aralık 2026 · **Kapsam:** Google Chrome için "Apexa Connector (BETA)" tarayıcı eklentisi (pilot sürüm)

Bu politika, Apexa Connector tarayıcı eklentisinin hangi bilgileri nasıl işlediğini ve eklentiyle aktarılan bilgilerin
Apexa'da nasıl işlendiğini açıklar. Apexa'nın genel veri işleme faaliyetleri için
[Apexa Gizlilik Politikası](https://github.com/dorukgunveren/-apexa-privacy-policy/blob/main/README.md) geçerlidir. Bu
politikada açıkça düzenlenmeyen konularda genel politika uygulanır. Eklenti beta testi içindir ve yalnızca davet edilen
pilot kullanıcılara açıktır. Pilot, genel kullanıma açılmış bir üretim hizmeti değildir.

## 1. Hizmet sağlayıcısı

Apexa ve Apexa Connector'ın hizmet sağlayıcısı **ANATOLİAECAMPUS EĞİTİM DANIŞMANLIK PAZARLAMA TİCARET LİMİTED ŞTİ.**
(limited şirket).

- **İş yeri adresi:** Esenevler Mah. Özgüneş Sk. B Blok Ekşioğlu Ufuk Sitesi No: 5 B, İç Kapı No: 43, Ümraniye/İstanbul, Türkiye
- **Gizlilik, kişisel veriler ve başvurular:** destek@apexa.net.tr

## 2. Eklenti ne işe yarar?

Apexa Connector, Apexa'yı kullanan mali müşavirlik ofislerinin LUCA muhasebe yazılımındaki mükellef bilgilerini
Apexa'ya aktarmasını sağlar. Eklenti **salt okunurdur**. LUCA'da kayıt, fiş veya muhasebe kaydı oluşturmaz, değiştirmez
veya silmez. Okuyacağı ekrana ulaşmak için yalnızca LUCA menüsünde gezinir ve firma ile dönem seçimi yapar.

Eklenti yalnızca şu koşulların hepsi sağlandığında çalışır:
- İşlemi, Apexa'da oturum açmış bir kullanıcı Apexa pilot adresinden (`https://hg.apexa.net.tr`) başlatır.
- Apexa, işlemin o kullanıcı hesabından başlatıldığını gösteren geçerli bir hesap kanıtı üretir (§5).
- LUCA sekmesi tanımlı LUCA uygulama sunucularından birindedir (`https://auygs01.luca.com.tr` …
  `https://auygs30.luca.com.tr`).
- Eklentinin kendi izin penceresinde okumaya onay verilir ya da kullanıcı o LUCA sunucusu ve o Apexa hesabı için daha
  önce açıkça "Her zaman izin ver"i seçmiştir (§6).

Birden fazla LUCA sekmesi açıksa eklenti hiçbir şey okumaz ve fazla sekmenin kapatılmasını ister. İşlem sırasında
sekme başka bir sayfaya geçerse okuma durdurulur.

## 3. Hangi bilgileri okur?

Okunan bilgiler, yalnızca kullanıcının başlattığı işlem için ve yalnızca LUCA'da açık olan ekranlardan alınır:

| İşlem | Okunan bilgiler |
|---|---|
| Mükellef listesi | LUCA Müşteri Listesi'nde görünen satırlardan unvan (gerçek kişilerde ad soyad), VKN ve TCKN |
| Mükellef kartları (isteğe bağlı) | Vergi dairesi, faaliyet kodu ve açıklaması, MERSİS numarası, kuruluş/kapanış tarihi, hukuki statü, dönem listesi, son dönemin sınıf/beyan şekli |
| Muhasebe bilgileri | Seçilen mükellef ve dönem için hesap planındaki hesaplar (kod ve ad) ya da İşletme / Serbest Meslek gelir-gider seçenekleri |

Eklenti şunları **okumaz**:
- LUCA kullanıcı adınız, şifreniz, çerezleriniz veya oturum anahtarlarınız
- Mükellef kartlarının İletişim ve Diğer sekmeleri
- Fiş, fatura veya hareket kayıtlarınız
- Tarama geçmişiniz
- Tanımlı LUCA sunucuları dışındaki hiçbir web sitesi

## 4. Bilgiler nereye gider?

1. **Tarayıcınızın içinde:** Eklenti, okuduğu bilgileri yalnızca aynı tarayıcıda açık olan Apexa pilot sayfanıza
   iletir. Eklentinin kendisi internete bağlanmaz, bilgileri hiçbir sunucuya göndermez ve uzaktan kod çalıştırmaz.
2. **Apexa'ya kayıt:** Apexa sayfası bilgileri şifreli bağlantıyla Apexa sunucularına iletir:
   - Mükellef listesi ve kart bilgileri, siz Apexa'da listeyi gözden geçirip aktarımı onayladığınızda kaydedilir.
   - Yeni aktarılan bir mükellefin muhasebe bilgileri, yalnızca o mükellefin aktarımı tamamlandığında kaydedilir.
   - Kayıtlı bir mükellef için muhasebe bilgilerinin yenilenmesini başlattığınızda, okunan bilgiler o mükellefin kaydına
     doğrudan işlenir.
   - Muhasebe bilgileri okunmadan hemen önce Apexa, okumayı ilgili mükellefe bağlayan kısa süreli ve imzalı bir işlem
     bileti üretir. Bu amaçla mükellefin VKN veya TCKN'si Apexa sunucusuna iletilir.
3. **Altyapı:** Uygulama sunucuları Amazon Web Services Frankfurt (eu-central-1), veritabanı Supabase İrlanda
   (eu-west-1) bölgesindedir.
4. **Yapay zekâ ile muhasebe sınıflandırması:** Apexa'da bir belge (ör. perakende satış fişi) için muhasebe taslağı
   hazırlanırken, Apexa sunucusu aşağıdaki bilgileri Amazon Web Services Stockholm (eu-north-1) bölgesindeki Amazon
   Bedrock hizmetinde GPT-OSS modeliyle işler:
   - Mükellefin faaliyet bilgisi: Apexa'daki faaliyet profili ile faaliyet kodu ve açıklaması. Faaliyet kodu ve
     açıklaması bu eklentiyle LUCA mükellef kartından aktarılmış olabilir.
   - Uygun muhasebe seçenekleri: eklentiyle LUCA'dan aktarılan hesap planı hesap adları ya da İşletme / Serbest Meslek
     gelir-gider seçeneklerinin adları
   - Belge kalemlerinin açıklamaları ile işlemin yönü (gelir/gider) ve defter türü

   Mükellefin unvanı, adı soyadı, VKN'si ve TCKN'si bu işleme gönderilmez. Eklentinin kendisi Bedrock'a veya başka
   bir hizmete bilgi göndermez. Yapay zekâ işlemesinin ayrıntıları, sağlayıcı tarafındaki saklama ve günlükleme koşulları
   genel politikanın 8. bölümünde açıklanır.

Bilgiler satılmaz, reklam, kişiselleştirilmiş reklam veya profil çıkarma amacıyla kullanılmaz, kredi değerlendirmesi ya
da borç verme amacıyla kullanılmaz. Bilgiler; yetkili ofis kullanıcılarına, yalnızca hizmetin sunulması için yukarıdaki
altyapı sağlayıcılarına ve hukuken gerekli hâllerde yetkili mercilere aktarılır.

## 5. Hesap kanıtı

Eklenti, okuma işleminin gerçekten Apexa'da oturum açmış hesabınızdan başlatıldığını doğrulamak için bir hesap kanıtı
kullanır:
- Apexa sunucusu her işlem için kısa süreli (en fazla 120 saniye geçerli) ve Apexa tarafından imzalanmış bir kanıt
  üretir. Kanıt; Apexa kullanıcı kimliğinizden tek yönlü özet (SHA-256) ile türetilmiş bir hesap anahtarını, Apexa
  adresini, işlem türünü ve geçerlilik süresini içerir.
- Kanıt adınızı, e-posta adresinizi, parolanızı, oturum anahtarınızı veya LUCA bilgilerinizi içermez.
- Eklenti kanıtı, içine gömülü olan Apexa'nın herkese açık doğrulama anahtarıyla yalnızca tarayıcıda doğrular. Her kanıt
  yalnızca bir kez kabul edilir ve hiçbir sunucuya gönderilmez.

Hesap anahtarı adınızı veya e-postanızı göstermese de Apexa tarafından hesabınızla ilişkilendirilebilir. Bu nedenle
kişisel veri olarak değerlendirilir. Hesap kanıtı, kimlik doğrulama ve hizmet güvenliği amacıyla işlenir.

## 6. Onay ve iznin kaldırılması

- Her okuma öncesinde eklentinin kendi izin penceresi açılır: "Her zaman izin ver", "Yalnızca bu sefer" veya "Reddet".
  Pencere kapatılırsa ya da 60 saniye içinde yanıt verilmezse okuma yapılmaz.
- "Her zaman izin ver" yalnızca o Apexa adresi, o LUCA sunucusu, o Apexa hesabı ve o okuma kapsamı için geçerlidir.
  Eklentinin okuma kapsamı değişirse izin yeniden istenir.
- Kalıcı izni, Chrome araç çubuğundaki Apexa Connector menüsünden "İzni kaldır" ile istediğiniz an kaldırabilirsiniz.
- Eklentiyi kaldırdığınızda eklentinin tarayıcıdaki tüm kayıtları silinir.

## 7. Eklentinin tarayıcıda sakladıkları

Eklenti LUCA'dan okunan bilgileri tarayıcıda saklamaz. Yalnızca şunları tutar:

- **Kalıcı okuma izni** (yalnızca "Her zaman izin ver" seçildiyse; Chrome'un eklenti deposunda):
  - Apexa ve LUCA sunucu adresleri
  - İzin verilen okuma işlemleri ve kapsamın sürümü
  - İzin tarihi
  - §5'te açıklanan hesap anahtarı

  Bu kayıt yalnızca eklentinin kendi sayfalarınca okunabilir, LUCA veya diğer web sayfaları okuyamaz. En fazla 16 kayıt
  tutulur. Siz kaldırana ya da eklentiyi silene kadar saklanır.
- **Açık LUCA sekmesinin teknik kaydı:** sekme ve belge kimliği ile LUCA sunucu adresi. Bu kayıt yalnızca tarayıcı
  oturumu süresince tutulur ve tarayıcı kapanınca silinir.

## 8. Aktarılan verilerin saklanması ve silinmesi

- Eklentideki izni kaldırmak ya da eklentiyi silmek, daha önce Apexa'ya aktarılmış mükellef ve muhasebe bilgilerini
  silmez.
- Aktarılan bilgiler ilgili ofisin Apexa kayıtlarında, ofisin talimatları, kanuni saklama yükümlülükleri ve hukuki
  hakların korunması amaçları dikkate alınarak tutulur.
- Kategori bazında kesin saklama ve yedek imha süreleri bu aşamada belirlenmemiştir. Otomatik ve anında kalıcı silme
  sağlandığı ileri sürülmemektedir.
- Hesabınızın veya kişisel verilerinizin silinmesi talebinizi, hesabınıza bağlı e-posta adresinizden "Hesap silme
  talebi" konusuyla destek@apexa.net.tr adresine iletebilirsiniz. Hesap ve ilişkili verilerin silinmesine yönelik teknik
  süreç henüz tamamlanmamıştır. Talebin gönderilmesi, verilerin otomatik olarak silindiği anlamına gelmez.
- Ayrıntılar genel politikanın 13. bölümündedir.

## 9. Veri işleme rolleri ve hukuki dayanak

- **Mükellef bilgileri:** Hangi mükellef bilgilerinin hangi amaçla işleneceğini belirleyen taraf, kural olarak Apexa'yı
  kullanan mali müşavirlik ofisi veya meslek mensubudur ve veri sorumlusudur. Hizmet sağlayıcısı bu bilgileri ofisin
  hukuka uygun talimatları doğrultusunda, hizmeti sunmak amacıyla işlediği ölçüde veri işleyendir. Bu işlemlerin hukuki
  sebebini ve mükelleflere yapılacak aydınlatmayı ilgili ofis belirler.
- **Hesap kanıtı, onay ve güvenlik kayıtları:** Hizmet sağlayıcısı, kimlik doğrulama ve hizmet güvenliği bakımından
  veri sorumlusudur. Bu işlemler, 6698 sayılı Kişisel Verilerin Korunması Kanunu'nun (KVKK) 5/2-c ve 5/2-f maddeleri
  çerçevesinde değerlendirilir.
- Eklentideki onay penceresi, okuma işlemine izin vermek için teknik bir onaydır. KVKK anlamında açık rıza beyanı
  değildir.

Ayrıntılar genel politikanın 2. ve 4. bölümlerindedir.

## 10. Yurt dışına aktarım

Yukarıdaki hizmet sağlayıcılarının kullanılması, kişisel verilerin Türkiye dışında (İrlanda, Almanya ve İsveç'teki
sunucularda) işlenmesi sonucunu doğurur. Aktarımlar için KVKK m. 8 ve m. 9 uyarınca ilgili hukuki şartların sağlanması
gerekir. Düzenli yurt dışı aktarımında, uygulanabilir işleme şartının yanında KVKK m. 9 kapsamında geçerli bir aktarım
dayanağının bulunması gerekir. Bu açıklama, herhangi bir standart sözleşmenin imzalandığı veya Kişisel Verileri Koruma
Kurumu'na bildirildiği yönünde bir taahhüt değildir. Ayrıntılar genel politikanın 10. bölümündedir.

## 11. Haklarınız ve iletişim

KVKK'nın 11. maddesi kapsamındaki haklarınızı kullanabilirsiniz. Bunlar arasında bilgi talep etme, düzeltme, silme,
aktarılan üçüncü kişileri öğrenme ve itiraz hakları bulunur.

- Başvurularınızı iş yeri adresine yazılı olarak veya sistemde kayıtlı e-posta adresinizden destek@apexa.net.tr
  adresine iletebilirsiniz. Diğer kanuni başvuru yöntemleri saklıdır.
- Başvurular, niteliğine göre en kısa sürede ve en geç otuz gün içinde sonuçlandırılır.
- Mükellef iseniz ve talebiniz bir ofisin sizin adınıza işlediği bilgilere ilişkinse, öncelikle o mali müşavirlik
  ofisine başvurmanız gerekir.
- Kanuni şikâyet yollarınız saklıdır.

Ayrıntılar genel politikanın 14. bölümündedir.

## 12. Chrome Web Store Kullanıcı Verileri Politikası ve Sınırlı Kullanım

Apexa Connector'ın kullanıcı verilerini kullanımı ve başka bir yere aktarması, Sınırlı Kullanım (Limited Use) koşulları
da dâhil olmak üzere Chrome Web Store Kullanıcı Verileri Politikasına uygundur. Buna göre:
- Veriler yalnızca eklentinin tek amacı için kullanılır: kullanıcının onayıyla LUCA'daki mükellef ve muhasebe
  bilgilerini salt okunur olarak Apexa'ya aktarmak ve bu bilgileri Apexa hizmetinde kullanıcıya sunmak.
- Veriler, bu amaç için gerekli olmadıkça, yasal zorunluluk ya da güvenlik (kötüye kullanımın önlenmesi) gerekmedikçe
  veya bir birleşme ya da devralma kapsamında olmadıkça üçüncü kişilere aktarılmaz.
- Veriler kişiselleştirilmiş reklam dâhil hiçbir reklam amacıyla kullanılmaz veya satılmaz.
- Veriler kredi değerliliğini belirlemek ya da borç verme amacıyla kullanılmaz.
- Veriler, kullanıcının açık onayı olmadıkça, güvenlik amaçları dışında veya yasal zorunluluk olmadıkça insanlar
  tarafından okunmaz. Hizmetin işleyişi için anonimleştirilmiş ve toplulaştırılmış kullanım bunun dışındadır.

## 13. Değişiklikler

Eklentinin okuduğu bilgiler, izinleri veya veri akışı değişirse bu politika, değişikliği içeren sürüm yayımlanmadan önce
güncellenir. Güncel sürüm bu adreste yayımlanır.

---

# Apexa Connector (BETA) Privacy Policy (English)

**Last updated:** 12 December 2026 · **Scope:** the "Apexa Connector (BETA)" Google Chrome extension (pilot release)

This policy explains what the Apexa Connector browser extension reads, and how Apexa handles the information it
brings into Apexa. The [Apexa Privacy Policy](https://github.com/dorukgunveren/-apexa-privacy-policy/blob/main/README.md)
covers Apexa in general and applies to anything this policy does not address. The Turkish version above prevails. The
extension is for beta testing and is available only to invited pilot users. The pilot is not a generally available
production service.

**Provider.** ANATOLİAECAMPUS EĞİTİM DANIŞMANLIK PAZARLAMA TİCARET LİMİTED ŞTİ. (limited company)
- Address: Esenevler Mah. Özgüneş Sk. B Blok Ekşioğlu Ufuk Sitesi No: 5 B, İç Kapı No: 43, Ümraniye/İstanbul, Türkiye
- Privacy contact and requests: destek@apexa.net.tr

**What it does.** The extension lets accounting offices that use Apexa bring taxpayer information from the LUCA
accounting software into Apexa. It is **read-only**. It never creates, changes or deletes LUCA records, vouchers or
journal entries. It only navigates LUCA's menu and selects the firm and period to reach the screen it reads.

It works only when all of these hold:
- A user signed in to Apexa starts the action on the Apexa pilot (`https://hg.apexa.net.tr`).
- Apexa issues a valid account proof for that user (see "Account proof").
- The LUCA tab is on one of the listed LUCA application servers (`https://auygs01.luca.com.tr` …
  `https://auygs30.luca.com.tr`).
- The read is approved in the extension's own consent window, or the user earlier chose "always allow" for that LUCA
  server and that Apexa account.

If more than one LUCA tab is open, it reads nothing. If the tab navigates away during an action, the read stops.

**What it reads.**
- From LUCA's customer list: the visible rows' taxpayer title (a person's name for individuals), tax number (VKN) and
  national ID number (TCKN).
- Optionally, from customer cards: tax office, activity code and description, MERSIS number, incorporation/closing
  date, legal status, period list, and the latest period's class/return type.
- Accounting information: the selected taxpayer's chart-of-accounts accounts (code and name) for the selected period,
  or its income/expense options.

It does **not** read:
- LUCA usernames, passwords, cookies or session tokens
- the Contact and Other tabs of customer cards
- vouchers, invoices or transactions
- browsing history
- any website other than the listed LUCA servers

**Where it goes.**
- **In your browser:** the extension passes what it reads only to your Apexa pilot page in the same browser. The
  extension itself makes no network requests, sends nothing to any server and runs no remote code.
- **Into Apexa:** the Apexa page sends the information to Apexa's servers over an encrypted connection.
  - The taxpayer list and card details are stored after you review and confirm the import in Apexa.
  - A newly imported taxpayer's accounting information is stored only once that taxpayer's import completes.
  - When you start an accounting refresh for an existing taxpayer, the information read is stored on that taxpayer
    directly.
  - Just before reading accounting information, Apexa issues a short-lived signed ticket that binds the read to the
    taxpayer. For this, the taxpayer's VKN or TCKN is sent to Apexa's server.
- **Infrastructure:** application servers on AWS Frankfurt (eu-central-1), database on Supabase Ireland (eu-west-1).
- **AI-assisted accounting classification:** when Apexa prepares an accounting draft for a document (for example a
  retail receipt), its server sends the following to the GPT-OSS model on Amazon Bedrock in AWS Stockholm
  (eu-north-1):
  - the taxpayer's activity information: the activity profile in Apexa, plus the activity code and description, which
    may have been imported from the LUCA customer card through this extension;
  - the candidate accounting options: the chart-of-accounts names, or the income/expense option names, imported from
    LUCA through this extension;
  - the document's item descriptions, the direction (income/expense) and the bookkeeping regime.

  The taxpayer's title, name, VKN and TCKN are not sent. The extension itself sends nothing to Bedrock or any other
  service. Section 8 of the general policy covers the provider's retention and logging terms.
- **Recipients:** information goes only to authorised office users, to the infrastructure providers above to run the
  service, and to authorities where the law requires.
- **Never:** information is not sold, used for advertising or profiling, or used for creditworthiness or lending.

**Account proof.** The extension checks that each read really comes from the Apexa account that is signed in.
- For each action, Apexa's server issues a short-lived proof (valid for at most 120 seconds) signed by Apexa. It holds:
  - an account key derived from your Apexa user ID with a one-way hash (SHA-256);
  - the Apexa address;
  - the type of action;
  - its validity period.
- It holds no name, email address, password, session token or LUCA information.
- The extension verifies the proof only in the browser, with Apexa's public verification key built into the extension.
  It accepts each proof once and never sends it to any server.

Apexa can link the account key to your account, so it is treated as personal data. It is processed for authentication
and service security.

**Consent and revocation.**
- A consent window appears before each read: "always allow", "only this time" or "deny". Closing it, or not answering
  within 60 seconds, means no read.
- "Always allow" covers only that Apexa address, that LUCA server, that Apexa account and that read scope. If the
  extension's read scope changes, it asks again.
- You can revoke it at any time with "İzni kaldır" in the extension's toolbar menu.
- Uninstalling the extension deletes all of its browser records.

**What the extension stores in your browser.** It stores no LUCA data. It keeps only:
- **A persistent read authorization**, only if you chose "always allow". It sits in Chrome's extension storage and
  holds:
  - the Apexa and LUCA server addresses;
  - the permitted read operations and the scope version;
  - the date;
  - the account key described above.

  Only the extension's own pages can read this record; LUCA and other web pages cannot. It keeps at most 16 records,
  until you revoke them or uninstall the extension.
- **A technical record of the open LUCA tab:** the tab and document ID and the LUCA server address. It lasts only for
  the browser session.

**Retention and deletion of imported data.**
- Revoking or uninstalling the extension does not delete information already imported into Apexa.
- Imported information stays in the office's Apexa records, subject to the office's instructions, statutory retention
  duties and the protection of legal rights.
- Retention and backup-destruction periods per category have not yet been set. Automatic, immediate permanent
  deletion is not claimed.
- To request deletion of your account or personal data, email destek@apexa.net.tr from your account's email address
  with the subject "Hesap silme talebi". The technical process for deleting accounts and related data is not yet
  complete. Sending a request does not mean the data is deleted automatically.
- See section 13 of the general policy.

**Roles and legal basis.**
- **Taxpayer data:** the accounting office that uses Apexa generally decides which taxpayer data is processed and why,
  and is the data controller. The provider processes that data as a processor, to the extent it does so on the
  office's lawful instructions to provide the service. The office determines the legal basis and the notice owed to
  taxpayers.
- **Account proof, consent and security records:** the provider is the controller for authentication and service
  security. This processing is assessed under Articles 5/2-c and 5/2-f of Turkey's Personal Data Protection Law
  No. 6698 (KVKK).
- The consent window is a technical authorization of the read. It is not explicit consent within the meaning of KVKK.
- See sections 2 and 4 of the general policy.

**Transfers abroad.** Using the providers above means personal data is processed outside Türkiye, on servers in
Ireland, Germany and Sweden.
- Transfers must meet the conditions of KVKK Articles 8 and 9.
- Regular transfers abroad need a valid transfer basis under KVKK Article 9, in addition to an applicable processing
  condition.
- This statement is not a representation that any standard contract has been signed or notified to the Personal Data
  Protection Authority.
- See section 10 of the general policy.

**Your rights and contact.**
- You may exercise your rights under KVKK Article 11, including access, correction, deletion, learning about recipients
  and objection.
- Send requests in writing to the address above, or from your registered email address to destek@apexa.net.tr. Other
  statutory channels remain available.
- Requests are answered as soon as possible and within thirty days at the latest.
- If you are a taxpayer and your request concerns data an accounting office processes on your behalf, contact that
  office first.
- Your statutory complaint routes remain available.

**Chrome Web Store User Data Policy and Limited Use.** Apexa Connector's use and transfer of information complies with
the Chrome Web Store User Data Policy, including the Limited Use requirements:
- Data is used only for the extension's single purpose: read-only transfer of taxpayer and accounting information from
  LUCA to Apexa with the user's consent, and presenting it to the user in Apexa.
- It is not transferred to third parties except as needed for that purpose, to comply with law, for security (abuse
  prevention), or as part of a merger or acquisition.
- It is not used or transferred for any advertising, including personalized advertising, and is not sold.
- It is not used to determine creditworthiness or for lending.
- Humans do not read it unless the user explicitly agrees, it is needed for security purposes, or the law requires it.
  Anonymized, aggregated use for the service's operation is outside this restriction.

**Changes.** If what the extension reads, its permissions or its data flow change, this policy is updated before the
release that makes the change. The current version is published at this address.
