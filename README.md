# Pety

[עברית](#עברית) · [English](#english)

---

## עברית

<div dir="rtl">

Pety הוא משחק חיות מחמד לשולחן העבודה, ל־Windows ול־Mac: אוספים חיות, והן נלחמות בזירה.

### הורדה והתקנה ב־Windows
**הדרך הקלה:** [Pety בחנות של מיקרוסופט](https://apps.microsoft.com/detail/9NJ8VDM53GSL). בחינם, ו־Windows מעדכן אותו לבד.

אפשר גם להתקין מקובץ:
1. נכנסים ל־**Releases** (בצד ימין של העמוד), לגרסה העליונה (Latest).
2. מורידים את הקובץ `Pety-Setup-<גרסה>.exe`.
3. לחיצה כפולה על הקובץ. ההתקנה היא למשתמש שלך בלבד ולא מבקשת הרשאות מנהל.

Pety מתעדכן לבד: כשיוצאת גרסה חדשה הוא מוריד אותה ברקע ושואל אם להפעיל מחדש עכשיו או אחר כך.
החיות והאוסף נשמרים גם בעדכון.

### אם Windows מציג חלון כחול
ייתכן שיופיע "Windows הגן על המחשב שלך" ("Windows protected your PC").
זה קורה כי המשחק עדיין לא חתום בחתימה דיגיטלית (code signing), אז Windows לא מכיר אותו.
אם הורדת אותו מהעמוד הזה: "מידע נוסף" ("More info"), ואז "הפעל בכל זאת" ("Run anyway").
אם יש ספק, לא מפעילים. אין צורך לכבות אנטי־וירוס או חומת אש.

### Mac
אם בגרסה העליונה יש גם קובץ `Pety-<גרסה>-mac.dmg`:
1. מורידים אותו, פותחים, וגוררים את Pety לתיקיית היישומים (Applications).
2. פותחים את Pety. ה־Mac יציג אזהרה, כי Pety ל־Mac לא חתום אצל Apple ולא נבדק על ידה. סוגרים את האזהרה.
3. נכנסים ל־**הגדרות המערכת** ← **פרטיות ואבטחה** (System Settings ← Privacy & Security), ולוחצים **לפתוח בכל זאת** (Open Anyway) ליד Pety. זה נדרש פעם אחת בכל גרסה שמורידים.

עושים את זה רק עם קובץ מהעמוד הזה. אם יש ספק, לא פותחים.
ב־Mac אין עדכון אוטומטי: כל גרסה חדשה מורידים מכאן, וגוררים במקום הישנה. החיות והאוסף נשמרים.

### פרטיות, בקצרה
- **על המחשב שלך:** האוסף, ההגדרות, שמות החברים והקודים שלהם ויומן תקלות. הם נשארים בתיקיית הנתונים של המשחק (`%APPDATA%\Pety`, וב־Mac: `~/Library/Application Support/Pety`) ולא נשלחים אלינו.
- **דרך השרת של Pety** (רק אחרי שבחרת שם לחברים, במסך הפתיחה, בפרופיל או בחלון החברים. כשהנראות היא "אף אחד" המשחק לא מתחבר לשרת):
  - כרטיס ציבורי (כינוי, חיה, חלון ראווה), מזהה שחקן אקראי ומפתחות הצפנה ציבוריים;
  - רשימת חברים וחסומים, כמזהים בלבד; בקשות חברות ותשובות שמחכות, עם הכרטיס של מי ששלח;
  - חיפוש לפי שם ומספר: המתג "אפשר למצוא אותי לפי שם ומספר" כבוי עד שמדליקים אותו (המשחק ממליץ להדליק, כדי שחברים מרשתות אחרות ימצאו אותך). רק כשהוא דולק נשמרים ברשימת החיפוש הכינוי וארבע הספרות (#), מזהה השחקן והמפתחות הציבוריים, הכרטיס (כינוי, חיה, זהב או לא) והזמן. רק מי שמקליד בדיוק את הכינוי והספרות מוצא, והוא יכול רק לשלוח בקשת חברות. אפשר לכבות בכל רגע, וזה מוחק את הרשומה; רשומה שלא רועננה 30 ימים נמחקת. גם בחירה ב"אף אחד" מוחקת אותה;
  - הודעות לחבר שלא מחובר: מוצפנות מקצה לקצה, נשמרות עד 7 ימים ונמחקות כשהן נמסרות;
  - "קרובים אליי": כתובת ה־IP הופכת לערך שאי אפשר לשחזר ממנו את הכתובת, ונשמרת בזיכרון בלבד;
  - חדרי קרב בין חברים, ודיווחים ששלחת על שחקן (המזהה שלו, הכינוי והסיבה);
  - פניות אלינו ("לכתוב ל-Pety"): את אלה אנחנו קוראים, והן נמחקות לכל המאוחר אחרי 90 ימים;
  - מתנות והודעות מאיתנו, וחסימה של מי שעובר על הכללים;
  - סיכומים בלבד, בלי מזהים ובלי שמות: כמה מחוברים עכשיו, כמה שיחקו ביום, בשבוע ובחודש, כמה חדשים, קרבות, מתנות ותקלות.
- **GitHub:** המשחק קורא משם אם יש גרסה חדשה (לא בגרסה מהחנות) ואיזו חתימה היא שלנו (`owner.json`, בכל הגרסאות). GitHub רואה את כתובת ה־IP שלך.
- **אין** פרסומות, אין כלי מדידה (analytics) של חברות אחרות ואין מעקב אחרי אדם מסוים, אין חשבון עם סיסמה, ולא נאספים מייל, שם אמיתי או מיקום.

המדיניות המלאה: [מדיניות הפרטיות](PRIVACY.md). איך משחקים יפה עם אחרים, ומה עושים אם מישהו מפריע: [כללים](RULES.md).

### יצירת קשר
שאלות, תקלות ובקשות מחיקה: maayandamri4@gmail.com

</div>

---

## English

Pety is a desktop pet game for Windows and Mac: collect pets, and they fight in the arena.

### Download and install on Windows
**The easy way:** [Pety in the Microsoft Store](https://apps.microsoft.com/detail/9NJ8VDM53GSL). It is free, and Windows keeps it up to date.

Or install it from a file:
1. Open **Releases** (on the right of this page) and pick the top one (Latest).
2. Download `Pety-Setup-<version>.exe`.
3. Double-click it. It installs for your Windows user only and asks for no admin rights.

Pety updates itself: when a new version is out it downloads it in the background and asks whether to restart now or later.
Your pets and collection are kept through updates.

### If Windows shows a blue window
You may see "Windows protected your PC" (SmartScreen).
That is because the game is not code-signed yet, so Windows doesn't know it.
If you downloaded it from this page: "More info", then "Run anyway".
If in doubt, don't run it. There is no need to turn off antivirus or the firewall.

### Mac
If the top release also has a file `Pety-<version>-mac.dmg`:
1. Download it, open it, and drag Pety to Applications.
2. Open Pety. Your Mac shows a warning, because Pety for the Mac is not signed with Apple and Apple hasn't checked it. Close the warning.
3. Go to **System Settings** > **Privacy & Security** and press **Open Anyway** next to Pety. This is needed once for each version you download.

Do this only with a file from this page. If in doubt, don't open it.
On a Mac there are no automatic updates: download each new version here and drag it over the old one. Your pets and collection are kept.

### Privacy, in short
- **On your computer:** your collection, settings, your friends' names and codes, and the game's log. They stay in the game's data folder (`%APPDATA%\Pety`, on a Mac `~/Library/Application Support/Pety`) and are not sent to us.
- **Through Pety's server** (only after you pick a name for friends: on the first-run screen, in your profile or in the Friends window. While your visibility is "nobody" the game doesn't connect to it):
  - a public card (nickname, pet, showcase), a random player id and public encryption keys;
  - your friend list and blocked list, as ids only; friend requests and answers that are waiting, with the sender's card;
  - find by name and number: the switch "People can find me by name and number" is off until you turn it on (the game recommends it, so that friends on other networks can find you). Only while it is on, the search list keeps your nickname and four digits (#), your player id and public keys, your card (nickname, pet, gold or not) and the time. Only someone who types your exact nickname and digits finds you, and they can only send a friend request. You can turn it off at any time, which deletes the entry; an entry not refreshed for 30 days is deleted. Choosing "nobody" deletes it too;
  - messages for a friend who is offline: end-to-end encrypted, kept for up to 7 days, deleted once delivered;
  - "Nearby": your IP address is turned into a value that can't be turned back into it, held in memory only;
  - fight rooms between friends, and reports you send about a player (their id, nickname and the reason);
  - what you write to us ("Write to Pety"): we do read this, and it is deleted after 90 days at the latest;
  - gifts and messages from us, and a block for a player who breaks the rules;
  - totals only, without ids or names: how many are connected now, how many played today, this week and this month, how many are new, fights, gifts and problems.
- **GitHub:** the game reads from it whether there is a new version (not in the Store version) and which signature is ours (`owner.json`, in every version). GitHub sees your IP address.
- **No** ads, no analytics tools from other companies and no following of a particular person, no account with a password; no email, real name or location is collected.

The full policy: [privacy policy](PRIVACY.md). Playing nicely with others, and what to do if someone bothers you: [rules](RULES.md).

### Contact
Questions, problems and deletion requests: maayandamri4@gmail.com
