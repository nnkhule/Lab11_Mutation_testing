# Lab 11 PIT mutation testing

**Оюутан:** Б. Энхбаяр  
**Оюутны код:** B232270018

## Орчны мэдээлэл

Эхний хэмжилтийг төслийн эх кодод хүрэлгүй, өгөгдсөн сул тестийн багцаар хийв. `java` нь PATH-аас Temurin 17.0.20.1-ийг, `mvn` нь `JAVA_HOME`-аас Temurin 21.0.5-ийг ажиллуулж байна. `pom.xml`-ийн `maven.compiler.release` 17 тул Maven 21-ээр ажиллуулсан ч төслийн bytecode Java 17-д зориулагдана. Орчны тушаалын гаралт:

```text
$ java -version
openjdk version "17.0.20.1" 2026-08-18
OpenJDK Runtime Environment Temurin-17.0.20.1+1 (build 17.0.20.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.20.1+1 (build 17.0.20.1+1, mixed mode, sharing)

$ mvn -version
Apache Maven 3.9.15
Maven home: C:\Program Files\apache-maven-3.9.15
Java version: 21.0.5, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-21.0.5.11-hotspot
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Бүрэн Maven гаралт `results/mvn-verify-start.txt` файлд хадгалагдсан.

## Эхний хэмжилт

JaCoCo 25/25 мөр буюу 100%, 38/41 салаа буюу 92.7% хамралт харуулсан. Гэвч PIT-ийн 63 мутантаас ердөө 17-г устгаж, mutation coverage 27% байв (`results/pit-start.txt`). Кодын мөрүүд тестээр гүйсэн ч үр дүнг шалгах assertion сул тул олон буруу хувилбар тестийг давж үлдсэн; хамралт нь гүйцэтгэсэн кодыг, mutation coverage нь тест буруу өөрчлөлтийг барьж буй эсэхийг хэмждэг.

## A Хэсэг амьд мутантуудын ангилал

Эхний PIT тайланд 46 мутант `SURVIVED`, 17 мутант `KILLED` гарсан. Доорх мөрийн дугаар, тоонууд PIT-ийн эхний тайлангийн кодуудыг заана. 46 амьд мутант бүгд тестийн дутагдал байв; equivalent мутант гэж ангилсан зүйл үлдээгүй.

| Мөр | Амьд мутантын төрөл, тоо | Ангилал | Арга хэмжээ |
|---:|---|---|---|
| 20 | `changed conditional boundary` ×2 | Тест дутуу | Онооны 0 болон 100 заагийг шалгах |
| 23–27 | `changed conditional boundary` ×4; `removed conditional` ×8; `replaced return value` ×5 | Тест дутуу | A/B/C/D/F хариу болон 90/80/70/60 заагийг яг утгаар шалгах |
| 36 | `Changed switch default to be first case` ×1 | Тест дутуу | F дүнтэй оноо агуулсан GPA тест нэмэх |
| 38, 40 | `Replaced double addition with subtraction` ×2 | Тест дутуу | GPA дундажийг яг утгаар шалгах |
| 44 | `replaced double return with 0.0d` ×1 | Тест дутуу | GPA-ийн үр дүнг яг утгаар шалгах |
| 48 | `changed conditional boundary` ×2; `removed conditional` ×1 | Тест дутуу | GPA-ийн 0 ба 4 хязгаарыг шалгах |
| 51 | `removed conditional - replaced equality check` ×2 | Тест дутуу | Сахилгын зөрчлийн нөхцөлийг яг 0 тэтгэлэг гэдгээр батлах |
| 52–54 | `changed conditional boundary` ×5; `removed conditional` ×10; `replaced int return` ×3 | Тест дутуу | 3.8/15, 3.4/12, 3.0 босго болон үр дүнг тус бүр шалгах |

`changed conditional boundary` мутантууд босгын яг утгуудыг шалгах тест байгаагүйг, `removed conditional` болон `replaced return value` мутантууд сул assertion-ууд бодит буруу үр дүнг барихгүйг харуулав. 36-р мөрийн мутант эхэндээ амьд үлдсэн боловч B2-д F оноотой хичээлийг GPA массивт оруулахад устсан: мутант F-г 4 оноо гэж тооцон GPA-г 2.8 болгох бөгөөд тест 2.0-г хүлээдэг (`results/pit-B2.txt` дахь `SwitchMutator` 1/1 устсан).

## B1 Яг утгыг шалгах assertion

`assertNotNull` болон муж шалгасан `assertTrue`-ийг `assertEquals` болгож, үсгэн дүн, GPA болон тэтгэлгийн хүлээгдсэн үр дүн бүрийг яг утгаар баталсан. PIT 63 мутантаас 45-г устгаж mutation coverage 27%-аас 71% болов (`results/pit-B1.txt`). Эхний 17 устгасантай харьцуулахад 28 нэмэлт мутант баригдсан; үлдсэн 18 мутантын ихэнх нь босгын утгуудын тест дутсаныг зааж байгаа тул B2-д тэдгээр заагийг нэмнэ.

## B2 Заагийн утгын тестүүд

90/89.99, 80/79.99, 70/69.99, 60/59.99, 0, 100 оноонууд; GPA тооцооны A/B/C/D/F бүх үсгэн дүн; тэтгэлгийн 3.8/15, 3.4/12, 3.0 босгууд болон GPA 0/4, кредит 0 хязгаарыг яг хариугаар шалгах тест нэмэв. Эцсийн хэмжилтээр PIT-ийн 63 мутант бүгд устаж mutation coverage болон test strength 100% боллоо (`results/pit-B2.txt`). Гурван хэмжилтийн явц:

| Хэмжилт | Устгасан мутант | Mutation coverage |
|---|---:|---:|
| Эхлэл | 17/63 | 27% |
| B1 assertion-ууд | 45/63 | 71% |
| B2 заагийн тестүүд | 63/63 | 100% |

Эцсийн JaCoCo үр дүн 25/25 мөр, 41/41 салаа; эхний хэмжилт нь 25/25 мөр, 38/41 салаа байсан (`results/jacoco-final.csv`). Эхний ба эцсийн тайлангийн зураг:

![JaCoCo эхний хэмжилт: 25/25 мөр, 38/41 салаа](results/jacoco-start.png)

![PIT эцсийн хэмжилт: 63/63 мутант устсан](results/pit-final.png)

## C Гар мутант ба equivalent мутант

`scholarship()` дахь `gpa >= 3.8` нөхцөлийг түр `gpa > 3.8` болгож ажиллуулахад `scholarship_thresholds_and_input_limits_returnExpectedAwards` тест унав: 100 хүлээсэн ч 70 буцсан (`results/mvn-test-manual-mutant.txt`, мөр 81). Эх кодыг дараа нь буцааж, commit-д зөвхөн анхны кодыг үлдээсэн. Equivalent мутантын жишээ болгон GPA нийлбэрийн `double total = 0;`-ийг `double total = 0.0;` болгож `mvn test` ажиллуулахад 8 тест бүгд амжилттай болсон (`results/mvn-test-equivalent-mutant.txt`); хоёр литерал хоёулаа double утга болж ижил 0-ээр эхлэх тул ажиглагдах зан төлөв өөрчлөгдөөгүй.

## Дүгнэлт

Хамралт нь ямар мөр, салаа ажилласныг хэмждэг болохоос assertion хүлээгдсэн үр дүнг зөв ялгаж байгааг батлахгүй. Иймээс эхний багц 100% мөрийн хамралттай байсан ч зөвхөн 27% mutation coverage өгсөн. Assertion-уудыг яг утгаар шалгуулж, босгын заагийн утгуудыг нэмсний дараа эцсийн mutation coverage 100% болов. Mutation testing нь тестийн шалгах чадварыг буруу хувилбаруудаар сорьж байгаа учир кодыг зүгээр ажиллуулснаас илүү хүчтэй нотолгоо өгдөг. AI-аар үүссэн тестүүд ч хамралт өндөр боловч сул шалгалттай байж болно. PIT тэдгээрт ямар буруу зан төлөвийг тест ялгахгүй байгааг илрүүлдэг. Тиймээс AI-ийн тестүүдийг mutation score болон гаргасан алдааны туршилтаар давхар шалгах хэрэгтэй.
