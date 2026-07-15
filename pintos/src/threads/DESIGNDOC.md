---- GRUP ----

>> Grup üyelerinizin adlarını ve e-posta adreslerini doldurun.

2021280005 Settar Berat ALBAYRAK settarberat.albayrak@ogr.deu.edu.tr
2023280130 Enes TOPRAK enes.toprak@ogr.deu.edu.tr


---- ÖN HAZIRLIKLAR ----

>> Teslimatınızla ilgili herhangi bir ön hazırlık yorumunuz varsa lütfen burada belirtin.

Kod WSL2 Ubuntu üzerinde, orijinal Pintos starter-kit üzerinden inşa edildi.
Tüm testler make check ile temiz geçmektedir.

>> Pintos dokümantasyonu, ders kitabı, ders notları dışında, teslimatınızı hazırlarken başvurduğunuz çevrimdışı veya çevrimiçi kaynakları belirtiniz.

- Stanford CS140 Pintos resmî yönergesi
- Operating System Concepts (10. baskı), Silberschatz vd.
- Pintos proje belgeleri (https://web.stanford.edu/class/cs140/projects/pintos/pintos.html)

                 ALARM SAATİ
                 ===========

---- VERİ YAPILARI ----

>> A1: Her yeni veya değiştirilen `struct` veya `struct` üyesi, global veya statik değişken, `typedef` veya enumerasyonun beyanını buraya kopyalayın. Her birinin amacını 25 kelime veya daha az bir şekilde tanımlayın.

devices/timer.c
static struct list sleep_list;
Uyuyan thread'leri tutan liste, timer_interrupt tarafından her tik kontrol edilir.

threads/thread.h — struct thread içine eklendi
int64_t wakeup_tick;
Thread'in uyanması gereken tik zamanı.

---- ALGORİTMALAR ----

>> A2: timer_sleep() fonksiyonuna yapılan bir çağrıda neler olduğunu, zamanlayıcı kesme işleyicisinin etkilerini kısaca açıklayın.

timer_sleep(n) çağrıldığında:

  1. intr_disable() ile kesmeler kapatılır.
  2. cur->wakeup_tick = timer_ticks() + n atanır.
  3. Thread sleep_list'e list_push_back() ile eklenir.
  4. thread_block() çağrılır; thread BLOCKED durumuna geçer.
  5. intr_set_level() ile kesmeler geri açılır.

timer_interrupt() her tik çalışır ve sleep_list taranır:

  ticks++;
  thread_tick(ticks);
  e = list_begin(&sleep_list);
  while (e != list_end(&sleep_list)) {
      t = list_entry(e, struct thread, elem);
      if (ticks >= t->wakeup_tick) {
          e = list_remove(e);
          thread_unblock(t);
      } else {
          e = list_next(e);
      }
  }

wakeup_tick'i geçmiş thread'ler listeden çıkarılır ve thread_unblock()
ile READY durumuna alınır.

>> A3: Zamanlayıcı kesme işleyicisi içinde harcanan süreyi minimize etmek için hangi adımlar atılmaktadır?

sleep_list'teki thread sayısı genellikle azdır. Kesme işleyicisi yalnızcabu listeyi tarar. Tüm thread'ler kontrol edilmez.
Listede gereksiz gezinmeyi önlemek için wakeup_tick geçmemiş thread'lere ulaşıldığında
döngü devam eder, çünkü listeye (push_back) ile ekleme yapılmıştır. Ağır işlemler (ready_list yeniden sıralama vb.) kesme dışında yapılır.

---- SENKRONİZASYON ----

>> A4: Birden fazla iş parçacığı aynı anda timer_sleep() fonksiyonunu çağırdığında yarış koşulları nasıl engellenir?

timer_sleep() içinde, sleep_list'e ekleme ve thread_block() çağrısı intr_disable() – intr_set_level() bloğu içinde yapılır.
Bu sayede birden fazla thread aynı anda listeye erişmeye çalışsa bile veri tutarsızlığı oluşmaz. Yani bütün liste değişikliği kesme kapalıyken gerçekleşir.

>> A5: timer_sleep() fonksiyonu çağrıldığında bir zamanlayıcı kesmesi meydana gelirse yarış koşulları nasıl engellenir?

wakeup_tick atanmadan ve sleep_list'e eklenmeden önce kesmeler devre dışı bırakılır. Dolayısıyla bu kritik bölgedeyken timer_interrupt() işleyicisi araya giremez.
Yarış koşulu oluşmaz.

---- GEREKÇE ----

>> A6: Bu tasarımı neden seçtiniz? Diğer düşündüğünüz tasarımlara kıyasla hangi açılardan daha üstün olduğunu düşünüyorsunuz?

Busy waiting yerine block/unblock uygulandı. Bu yaklaşımda uyuyan thread'ler CPU kullanmaz, yalnızca timer kesmesinde kısa bir liste taraması yapılır.
Alternatif olarak "kalan tik" sayacı tutulabilirdi (her tik azaltma), ancak mutlak wakeup_tick karşılaştırması daha temiz ve taşmaya karşı daha güvenlidir. 
Sıralı liste yerine heap yapısı düşünüldü. Ancakuyuyan thread sayısı küçük olduğundan fazladan karmaşıklık olurud.

             ÖNCELİKLE PLANLAMA
             ===================

---- VERİ YAPILARI ----

>> B1: Her yeni veya değiştirilen `struct` veya `struct` üyesi, global veya statik değişken, `typedef` veya enumerasyonun beyanını buraya kopyalayın. Her birinin amacını 25 kelime veya daha az bir şekilde tanımlayın.

threads/thread.h — struct thread içine eklendi 
int base_priority;
Donation öncesi thread'in orijinal önceliği, donation geri alınırken kullanılır. 

struct list locks;
Thread'in şu an tuttuğu kilitlerin listesi; donation hesabında kullanılır. 

struct lock *waiting_lock;
Thread'in beklediği kilit; beklemiyor ise NULL. İç içe donation zinciri kurar.

threads/synch.h — struct lock içine eklendi.
struct list_elem elem;
Thread'in locks listesine bağlanmak için kullanılan düğüm.

int max_priority;
Bu kilidi bekleyen thread'lerin maksimum önceliği; donation hesabında kullanılır.

>> B2: Öncelik bağışını izlemek için kullanılan veri yapısını açıklayın. Bir iç içe bağışı ASCII sanatı ile diyagramlayın. (Alternatif olarak, bir .png dosyası gönderin.)

Her thread, beklediği kilidi (waiting_lock) ve tuttuğu kilitleri
(locks list) takip eder. lock_acquire() bu zinciri takip ederek
en fazla 8 seviye derinliğe kadar öncelik bağışlar.

Bağış diyagramı (H→M→L zinciri):

  H (pri=33) ──waiting_lock──▶ LockB ◀──holder── M (base=32, pri=33)
                                                    │
                                              waiting_lock
                                                    │
                                                    ▼
                                                  LockA ◀──holder── L (base=31, pri=33)

  - H, LockB için M'yi bekliyor → M'ye öncelik bağışlar (32→33)
  - M, LockA için L'yi bekliyor → L'ye de aynı öncelik bağışlar (31→33)
  - LockB serbest bırakıldığında M önceliği base_priority'sine döner.
  - LockA serbest bırakıldığında L önceliği base_priority'sine döner.

---- ALGORİTMALAR ----

>> B3: Bir kilit, semafor veya koşul değişkeni için bekleyen en yüksek öncelikli iş parçacığının ilk önce uyanmasını nasıl sağlarsınız?

Semafor bekleme listesi (waiters) ve ready_list, list_insert_ordered() ile önceliğe göre sıralı tutulur. sema_up() çağrıldığında önce list_sort() ile liste yeniden sıralanır (donation nedeniyle öncelik değişmiş olabilir), ardından list_pop_front() ile en yüksek öncelikli thread alınır ve thread_unblock() ile uyandırılır.
Koşul değişkenleri için cond_signal() da waiters listesini cond_priority_cmp ile sıralar.

>> B4: lock_acquire() fonksiyonu bir öncelik bağışı oluşturduğunda olaylar sırasını açıklayın. İç içe bağış nasıl işlenir?

lock_acquire(lock) çağrıldığında:

  1. lock->holder != NULL ise bağış gereklidir:
     a. cur->waiting_lock = lock atanır.
     b. Zincir boyunca (en fazla 8 seviye) gezilir:
        - l->holder->priority < cur->priority ise
          l->holder->priority = cur->priority ve l->max_priority güncellenir.
        - Aksi hâlde zincir kesilir.
        - l = l->holder->waiting_lock ile bir sonraki seviyeye geçilir.
  2. sema_down() ile kilit beklenir (bloke olunabilir).
  3. Kilit alındıktan sonra:
     cur->waiting_lock = NULL
     lock->max_priority = cur->priority
     lock, cur->locks listesine eklenir.
     lock->holder = cur

>> B5: lock_release() fonksiyonu, yüksek öncelikli bir iş parçacığının beklediği bir kilit üzerinde çağrıldığında olaylar sırasını açıklayın.

lock_release(lock) çağrıldığında:

  1. lock, cur->locks listesinden çıkarılır.
  2. Thread'in önceliği yeniden hesaplanır:
     - locks listesi boşsa → priority = base_priority
     - Doluysa → kalan kilitlerin max_priority değerleri ve
       base_priority arasındaki en yüksek değer atanır.
  3. lock->holder = NULL yapılır.
  4. sema_up() çağrılır → bekleyen en yüksek öncelikli thread
     uyandırılır ve gerekirse işlemci o thread'e bırakılır.

---- SENKRONİZASYON ----

>> B6: thread_set_priority() fonksiyonunda potansiyel bir yarış koşulunu açıklayın ve uygulamanızın bunu nasıl engellediğini açıklayın. Bu yarış koşulunu engellemek için bir kilit kullanabilir misiniz?

thread_set_priority() çalışırken bir timer kesmesi gelebilir. Bu ready_list'e yeni bir thread ekleyebilir. Öncelik karşılaştırması bu
sırada yanlış sonuç verebilir. Uygulamamızda thread_higher_priority_waiting() fonksiyonu bu kontrolü yapar ve kesmeler kapalıyken çağrılmaz. Fakat
thread_set_priority() MLFQS modunda erken döner, normal modda ise base_priority ve priority güncellemesi atomik değişken ataması seviyesinde kalır.
Kilit kullanmak bu durumda uygun değildir. thread_set_priority() kesme bağlamından çağrılabilir ve kilitler kesme bağlamında kullanılamaz (sema_down uyuyabilir).

---- GEREKÇE ----

>> B7: Bu tasarımı neden seçtiniz? Diğer düşündüğünüz tasarımlara kıyasla hangi açılardan daha üstün olduğunu düşünüyorsunuz?

ready_list'in list_insert_ordered() ile her zaman sıralı tutulması, zamanlayıcının her seferinde listeyi taramasını gereksiz kılar. Her zaman en önden en yüksek öncelikli thread alınır. Donation için thread başına locks listesi ve waiting_lock zinciri, O(derinlik) karmaşıklığıyla iç içe bağışı verimli şekilde çözer.O(1) donation hesabı sağlar. Global tarama gerekmez. Merkezi bir "donation tablosu" dedik ancak çok karmaşık olduğu için vazgeçtik.

              GELİŞMİŞ PLANLAMA
              ==================

---- VERİ YAPILARI ----

>> C1: Her yeni veya değiştirilen `struct` veya `struct` üyesi, global veya statik değişken, `typedef` veya enumerasyonun beyanını buraya kopyalayın. Her birinin amacını 25 kelime veya daha az bir şekilde tanımlayın.

threads/thread.h — struct thread içine eklendi
int nice;
Thread'in nice değeri [-20, 20] CPU kullanım talebini azaltır.

int recent_cpu;
Thread'in yakın zamanda kullandığı CPU süresi 17.14 fixed-point formatında.(Stanford kaynaklarında verilen format)

threads/thread.c 
static int load_avg;
Sistemdeki ortalama hazır thread sayısı; 17.14 fixed-point formatında.

threads/fixed_point.h — yeni dosya
#define FP_F (1 << 14)
17.14 fixed-point formatı için ölçek faktörü. 2^14 = 16384.

/* 17.14 Fixed-point makroları: */
#define FP_F (1 << 14)

#define FP_INT(n)        ((n) * FP_F)
#define FP_TO_INT(x)     ((x) / FP_F)
#define FP_TO_INT_ROUND(x) (((x) >= 0) ? (((x) + FP_F/2) / FP_F) : (((x) - FP_F/2) / FP_F))
#define FP_ADD(x, y)     ((x) + (y))
#define FP_SUB(x, y)     ((x) - (y))
#define FP_ADD_INT(x, n) ((x) + (n) * FP_F)
#define FP_SUB_INT(x, n) ((x) - (n) * FP_F)
#define FP_MUL(x, y)     ((int64_t)(x) * (y) / FP_F)
#define FP_MUL_INT(x, n) ((x) * (n))
#define FP_DIV(x, y)     ((int64_t)(x) * FP_F / (y))
#define FP_DIV_INT(x, n) ((x) / (n))

---- ALGORİTMALAR ----

>> C2: A, B ve C iş parçacıklarının nice değerleri sırasıyla 0, 1 ve 2. Her birinin recent_cpu değeri 0. Aşağıdaki tabloyu doldurun ve her bir iş parçacığı için her bir zamanlayıcı tikinden sonra yapılan planlama kararını, öncelik ve recent_cpu değerlerini gösterin:

Formüller:
  priority = PRI_MAX - (recent_cpu / 4) - (nice * 2)  # B2.Calculating Priority Stanford pintos_7.html
  Eşit öncelikte mevcut thread çalışmaya devam eder.

timer  recent_cpu    priority   thread
ticks   A   B   C   A   B   C   to run
-----  --  --  --  --  --  --   ------
 0      0   0   0  63  61  59     A
 4      4   0   0  62  61  59     A
 8      8   0   0  61  61  59     A
12     12   0   0  60  61  59     B
16     12   4   0  60  60  59     B
20     12   8   0  60  59  59     A
24     16   8   0  59  59  59     A
28     20   8   0  58  59  59     B
32     20  12   0  58  58  59     C
36     20  12   4  58  58  58     C

>> C3: Planlayıcı spesifikasyonundaki herhangi bir belirsizlik tablodaki değerleri belirsiz hale getirdi mi? Eğer öyleyse, bunları çözmek için hangi kuralı kullandınız? Bu, planlayıcınızın davranışıyla uyumlu mu?

Eşit önceliğe sahip thread'ler arasında belirsizlik oluştu (örneğin tick 8'de A ve B'nin önceliği 61'de eşit). Spesifikasyon bu durumu
açıklamıyor. Bu yüzden eşit öncelikte mevcut threadi çalışmaya devam ettirdik (preempt yapılmaz). Bu, kodumuzda thread_higher_priority_waiting()
fonksiyonunun ">" (kesin büyük) kullanmasıyla sağlanır.

>> C4: Planlamayı kod içinde ve kesme bağlamı dışında yapılan işlerin maliyeti
>> arasında nasıl böldüğünüz, performansı nasıl etkiler?

Kesme bağlamında (timer_interrupt):
  - Her tik: çalışan thread'in recent_cpu'su 1 artırılır. (O(1))
  - Her 4 tik: tüm thread'lerin önceliği güncellenir. (O(n)). Sıralama  Worst-case O(n logn)
  - Her saniye: load_avg ve tüm thread'lerin recent_cpu'su güncellenir. (O(n))

Saniyede bir yapılan O(n) güncelleme nadirdir ve kabul edilebilir.
Her 4 tikte yapılan priority güncellemesi de kısa tutulur fakat priority listin yeniden sıralanma durumunda worst-case senaryo O(n logn) karmaşıklık verebilir.

---- GEREKÇE ----

>> C5: Tasarımınızı kısaca eleştirin, tasarım seçimlerinizdeki avantajları
>> ve dezavantajları belirtin.

Avantajlar:
  - Tek bir ready_list ile basit yönetim.
  - fixed_point.h makroları formülleri doğrudan kodlamaya olanak tanır.
  - thread_foreach() ile kolay ve temiz güncelleme.

Dezavantajlar:
  - Her 4 tikte tüm thread'lerin priority güncellenmesi O(n), çok
    sayıda thread varsa kesme işleyicisi uzar.
  - 64 ayrı öncelik kuyruğu (gerçek BSD MLFQS) hem O(1) zamanlamas
    hem daha verimli güncelleme sağlayabilirmiş.

Daha fazla zaman olsaydı: 64 kuyrukluk gerçek MLFQS yapısı ve
priority güncelleme zamanlayıcısını kesme dışına taşıma denenirdi.

>> C6: Görev, sabit nokta matematiği için ayrıntılı aritmetiği açıklasa da, bunu nasıl uygulayacağınız konusunda size açık bir yön bırakmaktadır. Bunu yaptığınız şekilde uygulamaya karar vermenizin nedeni nedir? Sabit nokta matematiği için bir soyutlama katmanı, yani soyut veri tipi ve/veya sabit nokta sayıları manipüle etmek için bir dizi fonksiyon veya makro oluşturduysanız, bunu neden yaptınız? Yapmadıysanız, neden yapmadınız?

fixed_point.h adlı ayrı bir dosya oluşturuldu.
  1. Okunabilirlik: FP_MUL(x,y), ((int64_t)(x)*(y)/FP_F) ifadesinden çok daha anlaşılır.
  2. Tutarlılık: 17.14 formatı tek yerden yönetilir. Taşma kontrolü merkezi olarak FP_F ile sağlanır.
Alternatif işlemler kodun her yerindetekrar eden karmaşık ifadeler oluştururdu kodu okumayı zorlaştırırdı.
Bazı formuller (priority,nice vb.) integerken, load avg gibi diğer formuller real sayıdır. Pintos "floating-point arithmetic"i kerneli
karmaşıklaştırdığı ve yavaşlattığı için desteklemez. # Standford pintos_7.html B.6 Fixed-point real arithmetic.