PickMe Driver KM Calculator - Android Studio Prototype Source

මෙම ZIP එක Android Studio project source එකකි; සූදානම් APK එකක් නොවේ.

දැනට ඇතුළත්:
- අවම සීමාව default රු. 80/KM; Settings තුළ වෙනස් කළ හැක.
- Accessibility Service මගින් තිරයේ කියවිය හැකි text එක ලබාගැනීම.
- Fare සහ පළමු KM අගය (Pickup), දෙවන KM අගය (Trip) හඳුනාගැනීම.
- Overlay එකෙන් රු./KM සහ කොළ/රතු තත්ත්වය පෙන්වීම.

වැදගත් සීමාවන්:
- PickMe තිරයේ text Accessibility tree එකට නිරාවරණය නොවන්නේ නම් කියවිය නොහැක.
- OCR / MediaProjection screen-capture fallback තවම implement කර නැත.
- KM අගයන් Accessibility text එකෙන් ලැබෙන අනුපිළිවෙළ අනුව ගන්නා නිසා සැබෑ PickMe app/device එකකින් පරීක්ෂා කළ යුතුය.
- මෙය Hire accept කිරීම හෝ PickMe පාලනය කිරීම සිදු නොකරයි.
- මෙම prototype එක දත්ත server එකකට යවන්නේ නැත.

Build:
1. Android Studio තුළ project folder එක Open කරන්න.
2. Gradle Sync කරන්න.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK එක install කර Accessibility සහ Display over other apps permissions ලබාදෙන්න.
5. PickMe Hire screen එකකින් පරීක්ෂා කරන්න.

Android SDK / Android Studio අවශ්‍යයි. මෙම source එක compile කර සැබෑ උපාංගයකින් පරීක්ෂා කිරීම අත්‍යවශ්‍යය.

Phone එකෙන් පමණක් APK එක Build කිරීම (GitHub cloud build):
1. GitHub.com හි නොමිලේ account එකක් සාදා New repository එකක් සාදන්න.
2. ZIP එක Extract කර ඇතුළත ඇති සියලුම project files/folders repository එකට upload කරන්න. .github folder එකත් ඇතුළත් කරන්න.
3. GitHub repository එකේ Actions tab එකට යන්න. "Build PickMe Driver KM APK" workflow එක තෝරා Run workflow ඔබන්න.
4. Build සාර්ථක නම් workflow run එකේ Artifacts යටතේ PickMeDriverKM-debug-apk download කරන්න.
5. ZIP artifact එක Extract කර app-debug.apk install කරන්න.
මෙයට internet සහ GitHub account එක අවශ්‍යයි. GitHub Actions build එක fail වුවහොත් log එකෙන් දෝෂය හඳුනාගෙන නිවැරදි කළ යුතුය.
