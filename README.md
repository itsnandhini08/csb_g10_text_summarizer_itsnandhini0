🔗c project live link: https://pz.run/4V42gsXQWGoVT


📁 GitHub la ippadi podu:
topic-text-summarizer/
├── main.c
├── README.md
└── MAIN_BOOK.md  <-- Idhu thaan Main Book!
---

📖 `MAIN_BOOK.md` - Full Copy Pannidu
📚 TOPIC-BASED TEXT SUMMARIZER - MAIN BOOK
The Complete Handbook

👤 Author: itsnandhini08 
💻 Language: C Language
📚 Project: Topic-Based Text Summarizer

---

PART 1: INTRODUCTION

1.1 Text Summarizer na Enna?
Periya paragraph-a padichu, adhula irukura mukkiyamana vishayathai mattum short-a sollura program thaan Text Summarizer.

Namma ellarum daily face pannura problem:
"Indha paragraph romba perusu, padikka time illa!"
"Exam ku notes-a short-a aakkanum!"

Adhuku answer thaan indha project.

1.2 Topic-Based na Enna?
Normal summarizer ellathaiyum serthu oru summary tharum.
Aana Topic-Based summarizer vera level!

> Oru paragraph la Sports + Technology + Health iruntha,
> Adha thani thaniya pirichu 3 summary tharum.

1.3 Yaaruku Use Aagum?
1. Students - Notes short panna
2. Exam ku padikiravanga - Revision ku
3. News padikiravanga - Mukkiyamana news mattum paakka
4. Teachers - Long answer-a short panna

1.4 Formula
> TEXT + TOPIC + SCORE = PERFECT SUMMARY

---

PART 2: BASIC CONCEPTS

2.1 Sentence na Enna?
Oru full karuthu mudiyura varaikum irukura words thaan Sentence.

Example: `AI is changing the world.`
C la namma `.` `!` `?` vachu sentence-a pirikkirom.

2.2 Topic na Enna?
Oru sentence eppo pathi pesuthu nu sollurathu thaan Topic.

| Topic | Example Words |
| :--- | :--- |
| TECHNOLOGY | AI, computer, data, software |
| SPORTS | cricket, football, match, win |
| HEALTH | doctor, disease, exercise, diet |
| EDUCATION | school, student, exam, teacher |
| FOOD & RECIPE | cook, rice, fry, masala |
| GENERAL | Edhuvum match aagalana |

2.3 Keyword na Enna?
Oru topic-a kandupudikka use pannura special word thaan Keyword.
Example: `cricket` nu vantha, adhu SPORTS topic.

2.4 Score na Enna?
Oru sentence evlo mukkiyam nu sollura mark thaan Score.

> Score = Keyword Match x 2 + Length Bonus

Keyword jasthi iruntha, Score jasthi. Score jasthi iruntha, Summary la varum.

2.5 Data Member na Enna?
Oru Struct / Class kulla irukura variable thaan Data Member.

```c
struct Topic {
    char name[50];          // Data Member
    char keywords[15][30];  // Data Member
    char sents[100][1000];  // Data Member
    int scores[100];        // Data Member
    int count;              // Data Member
};
2.6 Function na Enna?
Oru velaya seyyura block thaan Function.
Indha project la `to_lower()` nu oru function iruku. Adhu capital letter-a small letter-a mathum.

---

PART 3: TOPIC GUIDE - MAIN PART

3.1 TECHNOLOGY Irundha Enna Varum?
1. _AI is changing the world._
   Keywords: AI, technology
   Score: High

2. _AI software can analyze data very fast._
   Keywords: AI, software, data
   Score: High

3.2 SPORTS Irundha Enna Varum?
1. _Cricket is very popular in India._
   Keywords: Cricket
   Score: High

2. _The Indian team won the match._
   Keywords: team, match, won
   Score: High

3.3 HEALTH Irundha Enna Varum?
1. _Doctors say regular exercise keeps our body healthy._
   Keywords: Doctor, exercise, body, health

2. _A good diet helps to prevent many diseases._
   Keywords: diet, disease

3.4 EDUCATION Irundha Enna Varum?
1. _Students should study daily to pass exams._
   Keywords: Student, study, exam

2. _Teachers help students to learn new lessons._
   Keywords: Teacher, student, learn, lesson

3.5 FOOD & RECIPE Irundha Enna Varum?
1. _Heat oil in a pan and fry onions._
   Keywords: Heat, oil, fry

2. _Add chicken and cook for 15 minutes._
   Keywords: Add, chicken, cook

3.6 GENERAL Irundha Enna Varum?
Edha topic layum match aagala na, GENERAL la poduvom.
Adhu thappu illa, adhu oru safety box maari.

---

PART 4: HOW IT WORKS

4.1 Input - Paragraph Edu 🌅
User paragraph-a type pannuvan, illa file la irunthu edukuvom.

4.2 Sentence Split - Pirikku ☀️
`.` `!` `?` paathu full text-a thani thani sentence-a pirikkirom.

4.3 Topic Find - Kandupudi 🌙
Prathi sentence la keyword irukka nu paakkurom.
`AI` iruntha -> TECHNOLOGY
`Cricket` iruntha -> SPORTS

4.4 Score Podu
Keyword iruntha +2, Sentence perusa iruntha +1 bonus.

4.5 Summary Kaatu
Oru topic ku user 2 nu ketta, high score ulla 2 sentences-a mattum kaatuvom.

---

PART 5: QUICK & BUDGET GUIDE

5.1 Fast Summary - 1 Line Per Topic ⚡
Time illana idha sei:
./summarizer sample.txt 1
Revision ku super fast.

5.2 Detailed Summary - 3 Lines Per Topic
./summarizer sample.txt 3
Exam ku idhu best.

5.3 Healthy Study Method
1. Long answer-a copy pannu
2. Summarizer la podu
3. Topic-wise summary-a note panniko
4. Adha vachu revision pannu

---

PART 6: COMMON MISTAKES

1. _Thappu:_ Full stop podama type pannuradhu
   _Correct:_ Prathi sentence mudiyum bothu `.` podu, illana program pirikka mudiyadhu

2. _Thappu:_ Keyword-eh illaama ezhuthuradhu
   _Correct:_ `AI`, `cricket` maari clear-aana word use pannu

3. _Thappu:_ Romba chinna paragraph kodukkuradhu
   _Correct:_ Minimum 4-5 sentence kudutha thaan summary nalla varum

4. _Thappu:_ File name thappa kodukkuradhu
   _Correct:_ `./summarizer sample.txt 2` nu correct-a type pannu

---

PART 7: PROJECT EXPLANATION

7.1 Project la Enna Enna Iruku?
1. Text-a File la irunthu / Typing la irunthu edukkurathu
2. Sentence Splitting
3. 6 Topics - TECHNOLOGY, SPORTS, HEALTH, EDUCATION, FOOD, GENERAL
4. Keyword Matching - strstr()
5. Scoring System
6. Topic-wise Summary Printing

7.2 Enna Kathukalam?
1. How to use if-else in real project
2. How to use string in C - strstr(), strcpy(), tolower()
3. How to use struct & Data Members
4. How to use File Handling in C
5. How to make topic based app in C

7.3 How to Run?
gcc main.c -o summarizer
./summarizer sample.txt 2
---

PART 8: FUTURE IDEAS

Indha project ah innum perusa pannalam:
1. TF-IDF method use panni auto topic kandupudikurathu
2. User-eh pudhu topic add panna viduradhu
3. PDF file la irunthu summary edukkuradhu
4. Veg / Non-Veg maari sub-topic add pannuradhu
5. Web Version pannuradhu

---

CONCLUSION

Topic-Based Text Summarizer na periya vishayam illa. Periya paragraph-a padichu, topic-wise ah pirichu, mukkiyamana lines-a mattum eduthu kaaturathu thaan.

_Nee Ippo Enna Kathukita?_
1. Text-a sentence-a pirikkira method
2. Keyword vachu topic kandupudikkira method
3. Score vachu important sentence edukkira method
4. C la Data Member, Function, Struct epdi use pannuradhu

_Periya Paragraph-um Ippo Chinna Summary Aaidum! 😎_

---
👤 Author: itsnandhini08
📚 Topic-Based Text Summarizer - Main Book

---

📤 GitHub la epdi podanum?

1. Repo la poi **Add file > Create new file**
2. Name la `MAIN_BOOK.md` nu podu
3. Mela irukura full book ah paste pannu
4. **Commit changes** click pannu

Mudinjiduchu! Ippo un GitHub la full set irukum:
- `main.c` = Code
- `README.md` = Intro
- `MAIN_BOOK.md` = Main Book 🏆

Idha potacha? Link anupu pa!
