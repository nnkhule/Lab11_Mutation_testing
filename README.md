# Lab 11 PIT mutation testing

**Оюутан:** Б. Энхбаяр  
**Оюутны код:** B232270018

## Орчны мэдээлэл

Эхний хэмжилтийг төслийн эх кодод хүрэлгүй, өгөгдсөн сул тестийн багцаар хийв. `java -version`: OpenJDK 17.0.20.1 (Temurin), 2026-08-18; `mvn -version`: Apache Maven 3.9.15, Java 21.0.5. `results/mvn-verify-start.txt` дотор Maven-ийн бүрэн гаралт байна.

## Эхний хэмжилт

JaCoCo 25/25 мөр буюу 100%, 38/41 салаа буюу 92.7% хамралт харуулсан. Гэвч PIT-ийн 63 мутантаас ердөө 17-г устгаж, mutation coverage 27% байв (`results/pit-start.txt`). Кодын мөрүүд тестээр гүйсэн ч үр дүнг шалгах assertion сул тул олон буруу хувилбар тестийг давж үлдсэн; хамралт нь гүйцэтгэсэн кодыг, mutation coverage нь тест буруу өөрчлөлтийг барьж буй эсэхийг хэмждэг.

## A Хэсэг амьд мутантуудын ангилал

Эхний PIT тайланд 46 мутант `SURVIVED`, 17 мутант `KILLED` гарсан. Доорх мөрийн дугаар, тоонууд PIT-ийн эхний тайлангийн кодуудыг заана. Бүх `SURVIVED` мутантыг тест дутуу гэж үзсэнээс `ScholarshipCalculator.java`-ийн 36-р мөрийн switch default-ийн байр солигдсон ганц мутант equivalent байна.

| Мөр | Амьд мутантын төрөл, тоо | Ангилал | Арга хэмжээ |
|---:|---|---|---|
| 20 | `changed conditional boundary` ×2 | Тест дутуу | Онооны 0 болон 100 заагийг шалгах |
| 23–27 | `changed conditional boundary` ×4; `removed conditional` ×8; `replaced return value` ×5 | Тест дутуу | A/B/C/D/F хариу болон 90/80/70/60 заагийг яг утгаар шалгах |
| 36 | `Changed switch default to be first case` ×1 | Equivalent | `default`-ийн байр өөрчлөгдсөн ч switch-ийн утга өөрчлөгдөхгүй, default нь зөвхөн таарах case байхгүй үед ажиллана |
| 38, 40 | `Replaced double addition with subtraction` ×2 | Тест дутуу | GPA дундажийг яг утгаар шалгах |
| 44 | `replaced double return with 0.0d` ×1 | Тест дутуу | GPA-ийн үр дүнг яг утгаар шалгах |
| 48 | `changed conditional boundary` ×2; `removed conditional` ×1 | Тест дутуу | GPA-ийн 0 ба 4 хязгаарыг шалгах |
| 51 | `removed conditional - replaced equality check` ×2 | Тест дутуу | Сахилгын зөрчлийн нөхцөлийг яг 0 тэтгэлэг гэдгээр батлах |
| 52–54 | `changed conditional boundary` ×5; `removed conditional` ×10; `replaced int return` ×3 | Тест дутуу | 3.8/15, 3.4/12, 3.0 босго болон үр дүнг тус бүр шалгах |

`changed conditional boundary` мутантууд босгын яг утгуудыг шалгах тест байгаагүйг, `removed conditional` болон `replaced return value` мутантууд сул assertion-ууд бодит буруу үр дүнг барихгүйг харуулав. 36-р мөрийн мутант л зан төлөвийн өөрчлөлтгүй тул equivalent гэж ангилсан.

## B1 Яг утгыг шалгах assertion

`assertNotNull` болон муж шалгасан `assertTrue`-ийг `assertEquals` болгож, үсгэн дүн, GPA болон тэтгэлгийн хүлээгдсэн үр дүн бүрийг яг утгаар баталсан. PIT 63 мутантаас 45-г устгаж mutation coverage 27%-аас 71% болов (`results/pit-B1.txt`). Эхний 17 устгасантай харьцуулахад 28 нэмэлт мутант баригдсан; үлдсэн 18 мутантын ихэнх нь босгын утгуудын тест дутсаныг зааж байгаа тул B2-д тэдгээр заагийг нэмнэ.
