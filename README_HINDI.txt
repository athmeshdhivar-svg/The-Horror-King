THE HORROR KING — ANDROID APP SOURCE PROJECT

यह Android Studio project है; ZIP अपने-आप install होने वाली APK नहीं है। APK बनाने के लिए नीचे दिए गए आसान तरीके अपनाएँ।

APP में अभी क्या है:
- Android app shell और mobile Horror Creator
- Topic, अवधि (5/8/10/15 मिनट), location और style चुनना
- Gemini API से Hindi horror story, character prompts और scene prompts
- हर scene के लिए चार 6–8 सेकंड motion prompts
- TXT/JSON फाइल को Android Downloads में सेव करना
- Prompt/पूरा pack कॉपी करना और Hindi voice preview

मोबाइल से APK बनाने का तरीका (GitHub Actions):
1. ZIP extract करें।
2. GitHub पर नया खाली repository बनाएँ।
3. इस project के अंदर की सभी फाइलें repository में upload करें (root में build.gradle, settings.gradle और app/ होना चाहिए)।
4. GitHub repository में Actions tab खोलें।
5. “Build The Horror King APK” workflow चुनकर Run workflow दबाएँ।
6. Build पूरा होने पर नीचे Artifacts में “The-Horror-King-debug-apk” डाउनलोड करें।
7. ZIP artifact खोलकर app-debug.apk फोन में डाउनलोड करें और install करें। फोन में “Install unknown apps” की अनुमति देनी पड़ सकती है।

Computer तरीका: Android Studio में project folder खोलें, Gradle Sync करें और Build > Build APK(s) चुनें।

महत्वपूर्ण सीमाएँ:
- इस environment में Android SDK/Gradle उपलब्ध नहीं है, इसलिए APK compile/test नहीं कर सका।
- यह पहला Android Creator ऐप है; यह अभी पुराने MuAPI VideoStudio से integrate नहीं है और अपने-आप पूरा 15-minute MP4 render नहीं करता।
- कहानी बनाने के लिए Google Gemini API key चाहिए; provider की free quota/terms लागू हैं। Motion video generation के लिए MuAPI/अन्य provider और उनकी API key/credits की अलग integration बाकी है।
- API key किसी के साथ साझा न करें।
