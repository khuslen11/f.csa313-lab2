# RoyalRoad JMeter Test Report

## Зорилго
RoyalRoad сайтын **Mother of Learning** зохиолын хуудсыг ачаалалтай нөхцөлд шалгаж үзэх.  
Энэ туршилтаар хэрэглэгч олон зэрэгцээ хайлт хийх болон зохиолын хуудас руу нэвтрэхэд ямар үр дүн гарч байгааг шалгасан.

## Тестийн Сценари
- **Users (Threads):** 50  
- **Ramp-up:** 10 секунд  
- **Loop Count:** 5  
- **Sampler-ууд:**
  1. Home Page (`GET https://www.royalroad.com/`)
  2. Search Request (`GET https://www.royalroad.com/fictions/search?title=mother%20of%20learning&globalFilters=true`)
  3. Mother of Learning Page (`GET https://www.royalroad.com/fiction/21220/mother-of-learning`)

## Чухал тохиргоо
- **Thread Group:** 50 хэрэглэгч, Ramp-up 10s, Loop 5  
- **Timers:** Байхгүй (хэрэглэгчдийн хүсэлт шууд дараалан илгээгдсэн)  
- **Listener-үүд:**
  - View Results Tree
  - Graph report
  - Summary Report
  - Aggregate Report  

### Найдвартай ажиллагааны үзүүлэлтүүд
- **POFOD (Probability of Failure on Demand):**  
  Алдаа гарсан хүсэлтүүд / Нийт хүсэлтүүд = 98 / 1196 ≈ 0.08 (8%)

- **ROCOF (Rate of Occurrence of Failure):**  
  Алдаа гарсан хүсэлтүүд / Цаг хугацаа (секундэд тооцоход)  
  Туршилт ~120 секунд үргэлжилсэн гэж үзвэл:  
  98 / 120 ≈ 0.81 алдаа/секунд

### Үр дүн
- Дундаж хариулах хугацаа: ~0.3 секунд  
- Хамгийн удаан хариулах хугацаа: ~2 секунд  
- Амжилттай хүсэлт: 1098 / 1196 
- Алдаа: 98 (`HTTP 429 Too Many Requests`)  

---

## Алдаа
### **HTTP 429 Too Many Requests**
- RoyalRoad сервер тодорхой хугацаанд хэт олон хүсэлт илгээснийг илрүүлж, 429 код буцаасан.
- Энэ нь **rate limiting** хамгаалалтын арга хэмжээ бөгөөд сервер өөрийгөө хэт ачааллаас хамгаалсан байна.

---

## Дүгнэлт
- home page-ийг ажиллуулахад 223 удаа 2 redirect хийсэн
- 50 хэрэглэгч 10 секундийн дотор зэрэг орсон үед сервер эхэндээ тогтвортой байсан.  
- Харин loop давталтууд нэмэгдэх үед сервер 429 алдаа буцааж эхэлсэн.  
- Энэ нь RoyalRoad сайт **дундаж ачааллыг даах** ч өндөр зэрэгцээ хэрэглэгчийн үед хамгаалалтын горим ажилладаг болохыг харууллаа.  

---

## Тайлан
Тестийн дараа JMeter-ийн **HTML Report Dashboard** дараах командаар гаргасан:  

```bash
# Test plan ажиллуулах
jmeter -n -t Royalroad-test.jmx -l results.csv

# HTML тайлан үүсгэх
jmeter -g results.csv -o report