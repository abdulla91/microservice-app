# Java OCA & OCP Sertifikat Tədris Planı
## Sıfırdan Başlayanlar üçün — 4-5 Aylıq, Həftədə 2 Dəfə × 2 Saat

---

## Ümumi Baxış

| Mərhələ | Ay | Hədəf |
|---|---|---|
| **Mərhələ 1** | 1-2-ci ay | Java Əsasları + OCA mövzuları |
| **Mərhələ 2** | 3-cü ay | OCA tamamlama + Sınaq imtahanları |
| **Mərhələ 3** | 4-cü ay | OCP mövzuları |
| **Mərhələ 4** | 5-ci ay | OCP tamamlama + İmtahan hazırlığı |

> **Hesab:** Həftədə 2 dərs × 2 saat = 4 saat/həftə → 5 ayda ~80 saat təmas vaxtı.
> OCA üçün tövsiyə olunan: 40-60 saat, OCP üçün: 60-80 saat.

---

## Lazım olan resurslar

### Kitablar (OCA + OCP)
- 📘 *OCA: Oracle Certified Associate Java SE 8 Programmer I Study Guide* — Jeanne Boyarsky, Scott Selikoff
- 📗 *OCP: Oracle Certified Professional Java SE 8 Programmer II Study Guide* — Jeanne Boyarsky, Scott Selikoff

### Alətlər
- **IDE:** IntelliJ IDEA Community (pulsuz) və ya Eclipse
- **JDK:** OpenJDK 8 (OCA/OCP Java 8 standartına əsaslanır)
- **Praktika saytları:** [Enthuware Mock Exams](https://enthuware.com), [CodeRanch](https://coderanch.com)

---

## 1-ci Ay — Java Dünyasına Giriş + Tip Sistemi

### 1-ci Həftə — Dərs 1 & 2

**Dərs 1 (2 saat): Java Nədir? Mühit Qurulması**
- JVM, JDK, JRE arasındaki fərq
- Proqramın həyat dövrü: `.java` → `.class` → icra
- İlk proqram: `Hello, World!`
- `main` metodunun imzası və niyə belə yazıldığı
- `System.out.println` vs `System.out.print` vs `System.out.printf`

**Dərs 2 (2 saat): Paketlər, Import, Kompilyasiya**
- Paket strukturu (`package`, `import`)
- Wildcard import (`import java.util.*`) — nə vaxt istifadə edilir, nə vaxt istifadə edilmir
- `javac` və `java` əmrləri ilə manual kompilyasiya
- **OCA Tələsi:** `import java.lang.*` avtomatik gəlir, əllə yazmağa ehtiyac yoxdur
- **Praktika:** IDE qur, 5 fərqli `Hello World` varyantı yaz

---

### 2-ci Həftə — Dərs 3 & 4

**Dərs 3 (2 saat): Primitiv Tiplər və Dəyişənlər**
- 8 primitiv tip: `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`
- Hər birinin ölçüsü, diapazon dəyərləri (OCA-da çıxır!)
- Literal ifadələr: `100_000`, `0xFF`, `0b1010`, `3.14f`, `3.14d`
- `var` açar sözü (Java 10+, OCP-də çıxır)
- Dəyişən adlandırma qaydaları

**Dərs 4 (2 saat): Tip Çevirmələri (Casting)**
- Widening (avtomatik) vs Narrowing (məcburi) casting
- `int` → `long` vs `long` → `int`
- `char` ↔ `int` çevirmələri
- Overflow nədir, nə vaxt baş verir?
- **OCA Tələsi:** `byte b = 40 + 9;` — bu kompilyasiya olur mu?
- **Praktika:** 10 casting tapşırığı həll et

---

### 3-cü Həftə — Dərs 5 & 6

**Dərs 5 (2 saat): Operatorlar**
- Arifmetik: `+`, `-`, `*`, `/`, `%`
- Artırma/Azaltma: `++x` vs `x++` (pre vs post — OCA-da çox çıxır!)
- Müqayisə: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Məntiqi: `&`, `|`, `^`, `!`, `&&`, `||` (short-circuit fərqi!)
- Bit operatorları: `~`, `<<`, `>>`, `>>>` (OCP üçün bilmək lazımdır)

**Dərs 6 (2 saat): Operator Prioriteti və String Birləşməsi**
- Operator prioritet cədvəli (əzbərləmək lazım olan sıra)
- `+` operatorunun `String` ilə davranışı
- `"5" + 2 + 3` vs `2 + 3 + "5"` — fərq nədir?
- Ternary operator: `condition ? a : b`
- **Praktika:** 15 operator ifadəsinin nəticəsini əl ilə hesabla, sonra yoxla

---

### 4-cü Həftə — Dərs 7 & 8

**Dərs 7 (2 saat): Nəzarət Axını — if/else, switch**
- `if`, `else if`, `else` blokları
- Switch statement: `case`, `break`, `default`
- **OCA Tələsi:** Switch-də `break` olmasa nə olur? (fall-through)
- Switch-də hansı tiplər istifadə oluna bilər? (`int`, `char`, `String`, `enum` — `long` olmaz!)
- Switch expression (Java 14+) — OCP üçün qeyd

**Dərs 8 (2 saat): Dövrlər — for, while, do-while**
- `for` dövrünün 3 hissəsi (init; condition; update)
- `while` vs `do-while` fərqi
- İnfinite loop nədir, nə vaxt yazılır?
- `break` və `continue`
- Labeled break/continue (OCA-da çıxır!)
- **Praktika:** FizzBuzz, ulduz piramidaları, sadə axtarış alqoritmləri

---

## 2-ci Ay — OOP Əsasları

### 5-ci Həftə — Dərs 9 & 10

**Dərs 9 (2 saat): Massivlər (Arrays)**
- Massiv elan etmə: `int[] arr`, `int arr[]` (hər ikisi keçərlidir — OCA tələsi!)
- Massiv yaratma: `new int[5]`, `{1, 2, 3}`
- Çox ölçülü massivlər: `int[][] matrix`
- `arr.length` (metod deyil, field!)
- `ArrayIndexOutOfBoundsException`
- `java.util.Arrays`: `sort()`, `binarySearch()`, `copyOf()`

**Dərs 10 (2 saat): String Sinifi — Dərindən**
- `String` immutable-dır — niyə? Necə?
- String pool: `"hello" == "hello"` vs `new String("hello")`
- Mühüm metodlar: `length()`, `charAt()`, `indexOf()`, `substring()`, `toUpperCase()`, `trim()`, `contains()`, `replace()`, `startsWith()`, `endsWith()`
- `String` müqayisəsi: `==` vs `.equals()` vs `.equalsIgnoreCase()`
- **OCA Tələsi:** `substring(beginIndex, endIndex)` — endIndex daxildir mi?

---

### 6-cı Həftə — Dərs 11 & 12

**Dərs 11 (2 saat): StringBuilder**
- `StringBuilder` vs `String` — performans fərqi niyədir?
- Mühüm metodlar: `append()`, `insert()`, `delete()`, `reverse()`, `replace()`, `charAt()`, `indexOf()`
- `StringBuilder` mutable-dır — zəncir çağırışlar (method chaining)
- `StringBuffer` — thread-safe variantı (OCP mövzusu)
- **OCA Tələsi:** `StringBuilder` `length()` vs `capacity()` fərqi

**Dərs 12 (2 saat): Siniflər, Obyektlər, Konstruktorlar**
- Sinif strukturu: field, method, constructor
- `new` açar sözü ilə obyekt yaratmaq
- Default konstruktor — nə vaxt avtomatik yaranır?
- Konstruktor overloading
- `this()` ilə konstruktordan konstruktor çağırmaq
- İnstance initializer block
- **Praktika:** `BankAccount`, `Student`, `Rectangle` sinifləri yaz

---

### 7-ci Həftə — Dərs 13 & 14

**Dərs 13 (2 saat): Encapsulation + static**
- Access modifiers: `public`, `protected`, `default` (package-private), `private`
- Getter/Setter yazma standartları (JavaBean konvensiyası)
- `static` field və metodlar — sinifə aid, obyektə deyil
- `static` bloklar
- `static` metoddan `instance` üzvlərə müraciət olunarmı?
- **OCA Tələsi:** `this` açar sözü `static` metodda istifadə olunarmı?

**Dərs 14 (2 saat): Metodlar — Dərindən**
- Method imzası, overloading qaydaları
- Varargs: `int... numbers` — nə vaxt istifadə edilir?
- Parametr ötürmə: pass-by-value vs pass-by-reference (Java-da həmişə pass-by-value!)
- Return tipləri, `void`
- Method-da auto-unboxing tələləri
- **Praktika:** Calculator sinifi — tam overloaded metodlar ilə

---

### 8-ci Həftə — Dərs 15 & 16

**Dərs 15 (2 saat): Varislik (Inheritance)**
- `extends` açar sözü
- Method overriding — qaydaları (eyni imza, eyni/geniş access modifier, eyni/dar exception)
- `@Override` annotasiyası — niyə vacibdir?
- `super` açar sözü ilə parent metod/konstruktor çağırmaq
- `final` sinif, `final` metod, `final` dəyişən
- `instanceof` operatoru

**Dərs 16 (2 saat): Polimorfizm**
- Compile-time vs Runtime polimorfizmi
- Virtual method dispatch — hansı metodun çağırılacağını necə bilmək olar?
- Reference type vs Object type fərqi
- Casting: upcasting (avtomatik) vs downcasting (məcburi)
- `ClassCastException` — nə vaxt baş verir?
- **OCA Tələsi:** Casting zamanı hansı metodlar görünür?

---

## 3-cü Ay — OCA Tamamlama + İstisna İdarəetmə

### 9-cu Həftə — Dərs 17 & 18

**Dərs 17 (2 saat): Abstract Siniflər və İnterfeyslər**
- `abstract` sinif: obyekt yaradıla bilməz, amma konstruktoru var
- `abstract` metod: imzası var, gövdəsi yoxdur
- İnterfeys: `interface` açar sözü, bütün metodlar public abstract (Java 8 öncəsi)
- İnterfeysdə `default` metodlar (Java 8)
- İnterfeysdə `static` metodlar (Java 8)
- Bir sinif birdən çox interfeysi `implements` edə bilər
- **OCA Tələsi:** İnterfeysdəki sabit dəyişənlər `public static final` sayılır

**Dərs 18 (2 saat): İnterfeys vs Abstract Sinif + enum**
- Nə zaman abstract sinif, nə zaman interfeys seçilir?
- `enum` tipi: sabitlər məcmusu
- `enum` metodları: `values()`, `ordinal()`, `name()`
- `enum` konstruktoru, `enum`-da sahələr
- Switch-də `enum` istifadəsi
- **Praktika:** `Shape` iyerarxiyası, `DayOfWeek` enum-u

---

### 10-cu Həftə — Dərs 19 & 20

**Dərs 19 (2 saat): İstisnalar (Exceptions) — Əsaslar**
- İstisna iyerarxiyası: `Throwable` → `Error` / `Exception`
- Checked vs Unchecked exception fərqi
- Ən çox rast gəlinən istisnalar:
  - `NullPointerException`, `ArrayIndexOutOfBoundsException`
  - `ClassCastException`, `StackOverflowError`
  - `NumberFormatException`, `IllegalArgumentException`
- `try-catch-finally` bloku
- `finally` bloku — həmişə işləyirmi? (bəli, `System.exit()` istisna olmaqla)

**Dərs 20 (2 saat): İstisnalar — İrəli Səviyyə**
- Çoxlu `catch` blokları — sıra əhəmiyyəti
- Multi-catch: `catch (IOException | SQLException e)`
- `try-with-resources` (Java 7) — `AutoCloseable`
- `throws` vs `throw` fərqi
- Öz istisna sinifini yaratmaq
- İstisnaların zəncir çağırışda ötürülməsi (exception propagation)
- **OCA Tələsi:** `finally`-də `return` varsa, `try`-dəki `return` nə olur?

---

### 11-ci Həftə — Dərs 21 & 22

**Dərs 21 (2 saat): Java API — Date/Time (Java 8)**
- Köhnə `Date` və `Calendar` sinifləri (niyə problematikdir?)
- `LocalDate`, `LocalTime`, `LocalDateTime`
- `Period` vs `Duration`
- `DateTimeFormatter`
- `ZonedDateTime`, `ZoneId`
- Bütün bu siniflərin immutable olması
- **OCA/OCP Tələsi:** `LocalDate.of()` parametrləri, `plus/minus` metodları

**Dərs 22 (2 saat): Wrapper Siniflər + Autoboxing**
- `Integer`, `Long`, `Double`, `Boolean` və digərləri
- Autoboxing: `int` → `Integer`, Unboxing: `Integer` → `int`
- `Integer.parseInt()` vs `Integer.valueOf()` fərqi
- `Integer` cache: `-128` to `127` aralığında `==` doğru qaytarır!
- `NullPointerException` — unboxing zamanı `null` dəyər
- `Comparable` interfeysi ilə sıralama

---

### 12-ci Həftə — Dərs 23 & 24

**Dərs 23 (2 saat): OCA Mock Exam — I Tur**
- 60 sualdan ibarət OCA simulyasiya imtahanı (Enthuware və ya kitabdakı sınaq)
- Vaxt idarəetməsi: 150 dəqiqə = sual başına 2.5 dəq
- Düzgün olmayan cavabları işarələ

**Dərs 24 (2 saat): OCA Mock Exam — Analiz**
- Hər səhv sualın kök sebebini müəyyən et
- Zəif olan mövzulara görə geri qayıt
- OCA imtahanına qeydiyyat üçün oracle.com/certification
- **Hədəf:** Mock-da 70%+ almaq (real imtahanda 65% keçid balı)

---

## 4-cü Ay — OCP Mövzuları: Generics, Collections, Lambdalar

### 13-cü Həftə — Dərs 25 & 26

**Dərs 25 (2 saat): Generics**
- Generics niyə lazımdır? Type safety
- Generic sinif: `class Box<T>`
- Generic metod: `<T> T getFirst(List<T> list)`
- Bounded type parameters: `<T extends Number>`, `<T super Integer>`
- Wildcard: `<?>`, `<? extends T>`, `<? super T>`
- Type erasure — JVM-də generics necə işləyir
- **OCP Tələsi:** `List<Integer>` → `List<Number>` mümkündürmü?

**Dərs 26 (2 saat): Collections Framework — List, Queue**
- `Collection` interfeys iyerarxiyası
- `ArrayList` vs `LinkedList` — nə vaxt hansı?
- `List` metodları: `add()`, `remove()`, `get()`, `set()`, `contains()`, `size()`
- `ArrayDeque` — `Stack` və `Queue` əvəzedici
- `Collections` utility sinifi: `sort()`, `shuffle()`, `min()`, `max()`, `unmodifiableList()`
- **Praktika:** Todo siyahısı proqramı

---

### 14-cü Həftə — Dərs 27 & 28

**Dərs 27 (2 saat): Collections — Set, Map**
- `HashSet`, `LinkedHashSet`, `TreeSet` fərqləri
- `HashMap`, `LinkedHashMap`, `TreeMap` fərqləri
- `Map` metodları: `put()`, `get()`, `containsKey()`, `keySet()`, `values()`, `entrySet()`
- `equals()` və `hashCode()` müqaviləsi — niyə hər ikisini birlikdə override etmək lazımdır?
- **OCP Tələsi:** `hashCode()` eyni, `equals()` false — Map-da nə baş verir?

**Dərs 28 (2 saat): Lambda İfadələri**
- Funksional interfeys nədir? `@FunctionalInterface`
- Lambda sintaksisi: `(params) -> body`
- Dəyişən tutulması (variable capture) — effectively final qaydası
- Method references: `ClassName::methodName`, `obj::method`, `Class::new`
- Anonim sinif → Lambda çevrilməsi
- **Praktika:** `Comparator<String>` yazmaq: anonim sinif, lambda, method reference ilə

---

### 15-ci Həftə — Dərs 29 & 30

**Dərs 29 (2 saat): Built-in Funksional İnterfeyslər**
- `java.util.function` paketi:
  - `Predicate<T>` — `boolean test(T t)`
  - `Function<T, R>` — `R apply(T t)`
  - `Consumer<T>` — `void accept(T t)`
  - `Supplier<T>` — `T get()`
  - `UnaryOperator<T>`, `BinaryOperator<T>`
  - `BiPredicate<T,U>`, `BiFunction<T,U,R>`, `BiConsumer<T,U>`
- Primitiv variasiyalar: `IntPredicate`, `ToIntFunction`, `IntSupplier`
- **Praktika:** hər interfeys üçün 2-3 real həyat nümunəsi yaz

**Dərs 30 (2 saat): Stream API — Əsaslar**
- Stream nədir? Lazily evaluated pipeline
- Stream yaratmaq: `Collection.stream()`, `Stream.of()`, `Stream.iterate()`, `Stream.generate()`
- Intermediate (ara) əməliyyatlar: `filter()`, `map()`, `flatMap()`, `distinct()`, `sorted()`, `limit()`, `skip()`
- Terminal əməliyyatlar: `forEach()`, `collect()`, `count()`, `min()`, `max()`, `anyMatch()`, `allMatch()`, `noneMatch()`, `findFirst()`, `findAny()`
- Stream yalnız bir dəfə istifadə olunur!

---

### 16-cı Həftə — Dərs 31 & 32

**Dərs 31 (2 saat): Stream API — İrəli Səviyyə**
- `reduce()` — akkumulyasiya
- `collect()` ilə `Collectors`:
  - `toList()`, `toSet()`, `toMap()`
  - `groupingBy()`, `partitioningBy()`
  - `joining()`, `counting()`, `summarizingInt()`
- `Optional<T>` — null-dan qorunma
  - `Optional.of()`, `Optional.ofNullable()`, `Optional.empty()`
  - `isPresent()`, `get()`, `orElse()`, `orElseGet()`, `ifPresent()`
- Parallel streams: `parallelStream()` — nə zaman faydalıdır?

**Dərs 32 (2 saat): Primitiv Streams**
- `IntStream`, `LongStream`, `DoubleStream`
- `range()`, `rangeClosed()`
- `sum()`, `average()`, `min()`, `max()`, `summaryStatistics()`
- `mapToInt()`, `mapToObj()`, `asLongStream()`
- **OCP Tələsi:** `Stream<Integer>` vs `IntStream` — `sum()` metodu hansında var?
- **Praktika:** İstənilən kolleksiya üzərindən 10 stream pipeline yaz

---

## 5-ci Ay — OCP: I/O, Concurrency, JDBC + İmtahan Hazırlığı

### 17-ci Həftə — Dərs 33 & 34

**Dərs 33 (2 saat): Java I/O — Stream əsaslı**
- `InputStream`, `OutputStream`, `Reader`, `Writer` iyerarxiyası
- `FileInputStream`, `FileOutputStream`
- `BufferedReader`, `BufferedWriter` — niyə buffer lazımdır?
- `InputStreamReader` — byte → char körpüsü
- `PrintWriter`
- try-with-resources ilə fayl əməliyyatları
- Serialization: `Serializable`, `ObjectOutputStream`, `ObjectInputStream`, `transient`

**Dərs 34 (2 saat): NIO.2 — java.nio.file**
- `Path` interfeysi: `Paths.get()`, `Path.of()`
- `Files` utility sinifi:
  - `exists()`, `isDirectory()`, `isRegularFile()`
  - `copy()`, `move()`, `delete()`
  - `readAllLines()`, `write()`, `lines()`
  - `walk()`, `find()`, `list()`
- `Files.newBufferedReader()`, `Files.newBufferedWriter()`
- **OCP Tələsi:** `Path.resolve()`, `Path.relativize()`, `Path.normalize()` fərqləri

---

### 18-ci Həftə — Dərs 35 & 36

**Dərs 35 (2 saat): Concurrency — Əsaslar**
- Thread nədir? Process vs Thread
- `Thread` sinifi ilə thread yaratmaq
- `Runnable` interfeysi
- Thread həyat dövrü: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED
- `sleep()`, `join()`, `interrupt()`
- Race condition, data race problemləri
- `synchronized` açar söz — method və block səviyyəsində

**Dərs 36 (2 saat): Concurrency — ExecutorService**
- `ExecutorService`, `Executors` factory metodları
  - `newSingleThreadExecutor()`
  - `newFixedThreadPool(n)`
  - `newCachedThreadPool()`
- `submit()` vs `execute()`
- `Future<T>` — asinxron nəticə alma
- `Callable<T>` vs `Runnable`
- `shutdown()`, `shutdownNow()`, `awaitTermination()`
- `ScheduledExecutorService`

---

### 19-cu Həftə — Dərs 37 & 38

**Dərs 37 (2 saat): Concurrency — Thread-safe Strukturlar**
- `volatile` açar sözü
- `java.util.concurrent.atomic`: `AtomicInteger`, `AtomicBoolean`, `AtomicReference`
- `java.util.concurrent` kolleksiyalar:
  - `ConcurrentHashMap`, `CopyOnWriteArrayList`
  - `BlockingQueue`, `ArrayBlockingQueue`, `LinkedBlockingQueue`
- `ReentrantLock`, `ReadWriteLock`
- Deadlock nədir? Necə qarşısı alınır?
- **OCP Tələsi:** `synchronized` metod vs `synchronized(this)` blok

**Dərs 38 (2 saat): JDBC**
- JDBC arxitekturası: Driver, Connection, Statement, ResultSet
- Bağlantı qurmaq: `DriverManager.getConnection(url, user, pass)`
- `Statement` vs `PreparedStatement` — SQL injection təhlükəsi
- `executeQuery()`, `executeUpdate()`, `execute()`
- `ResultSet` ilə nəticə oxumaq
- `Connection`, `Statement`, `ResultSet` — bağlamaq sırası
- try-with-resources ilə JDBC
- `CallableStatement` (stored procedure)

---

### 20-ci Həftə — Dərs 39 & 40

**Dərs 39 (2 saat): OCP Mock Exam — I Tur**
- 85 sualdan ibarət OCP simulyasiya imtahanı
- Vaxt idarəetməsi: 150 dəqiqə = sual başına ~1.75 dəq
- Çətin sualları `?` ilə işarələ, asanları əvvəlcə həll et

**Dərs 40 (2 saat): Tam Baxış + İmtahan Strategiyası**
- Hər iki imtahan üçün zəif mövzuların son təkrarı
- İmtahan taktikası:
  - Sual gövdəsini deyil, kodu oxu
  - `//` şərhlərini diqqətlə izlə (çox vaxt tələdir)
  - Kompilyasiya xətası olan variantlar varsa, onları əvvəlcə elim et
- Psixoloji hazırlıq, imtahan günü tövsiyələri
- **Son tövsiyə:** Real imtahandan 2 həftə əvvəl qeydiyyat et

---

## Əlavə: Mövzu ilə Sertifikat Uyğunluğu

### OCA (1Z0-808) Mövzuları ✅
| Mövzu | Həftə |
|---|---|
| Java Əsasları, Paketlər | 1-2 |
| Primitiv Tiplər, Operatorlar | 2-3 |
| Nəzarət Axını, Dövrlər | 4 |
| Massivlər | 5 |
| String, StringBuilder | 5-6 |
| Siniflər, Metodlar, Encapsulation | 6-7 |
| Varislik, Polimorfizm | 8 |
| Abstract/Interface, Enum | 9 |
| İstisnalar | 10 |
| Date/Time, Wrapper | 11 |

### OCP (1Z0-809) Mövzuları ✅
| Mövzu | Həftə |
|---|---|
| Generics | 13 |
| Collections | 13-14 |
| Lambda, Funksional İnterfeyslər | 14-15 |
| Stream API | 15-16 |
| Optional | 16 |
| Java I/O | 17 |
| NIO.2 | 17 |
| Concurrency | 18-19 |
| JDBC | 19 |

---

## Həftəlik Öz-özünü Yoxlama Sualları

Hər dərs sonunda özünüzə soruşun:

1. Bu mövzudan OCA/OCP imtahanında hansı tələlər çıxa bilər?
2. Bugün öyrəndiklərimi başqa birinə izah edə bilərəmmi?
3. Bu mövzu ilə əlaqəli ən az 3 kod nümunəsi yaza bilərəmmi?

---

## İmtahan Məlumatları

| | OCA (1Z0-808) | OCP (1Z0-809) |
|---|---|---|
| Sual sayı | 80 | 85 |
| Vaxt | 150 dəqiqə | 150 dəqiqə |
| Keçid balı | 65% | 65% |
| Qiymət | ~$245 | ~$245 |
| Format | Multiple choice | Multiple choice |

> **Tövsiyə:** OCA-nı 3-cü ayın sonunda, OCP-ni isə 5-ci ayın sonunda ver.
> Hər imtahandan əvvəl ən az 3 tam mock exam həll et və 70%+ al.
