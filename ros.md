## <h2 dir='rtl' align='right'>💡 ما هو (ROS) Robot Operating System؟</h2>
![](https://razbotics.files.wordpress.com/2018/01/rosnetworking-680x365_c.png?w=680)<p dir='rtl' align='right'>

وفقًا لموقع ROS الإلكتروني ، "يعد نظام تشغيل الروبوت (ROS) إطارًا مرنًا لكتابة برامج الروبوت. إنها مجموعة من الأدوات والمكتبات والاتفاقيات التي تهدف إلى تبسيط مهمة إنشاء سلوك روبوت معقد وقوي عبر مجموعة واسعة من المنصات الروبوتية.
 نظام الـ  ROSوالمعروف بأنه نظام تشغيل الروبوتات في الوقت الحديث هو أشبه ببرنامج أو لغة برمجة متطورة يتم تشغيلها على كثير من البرامج والأنظمة والتطبيقات المتنوعة ، قبل أن تعرف ما هي مزايا وفكرة عمل نظام ROS ، فإنه من الضروري أن تعرف في البداية عن مصطلح Robotics Framework وهو عبارة عن مكتبات مختلفة تتواجد في كافة الروبوتات وتكون هي عبارة عن البناء الأساسي لهذا الروبوت، كما أنها تمنح الروبوت خاصية التحكم اليدوي أو الذاتي، ويتواجد Framework في كثير من أشكال الروبوتات مثل السيارة ذاتية القيادة والروبوتات التي يتم استخدامها في نقل البضائع وغير ذلك. ولكن بجانب كل ذلك فإن بناء الوظائف المختلفة لكل روبوت قد تستغرق المزيد من الوقت لذلك فإن الوظيفة الهامة لنظام ROS هو ترتيب المكتبات وتكوين وظائف الروبوتات بشكل سريع.
</p>

## <h2 dir='rtl' align='right'>📌 تثبيت Oracle Virtual Box:</h2>
<p dir='rtl' align='right'>سوف نستخدم كمبيوتر محمول يعمل بنظام Windows لإنشاء بيئة افتراضية لنظام Ubuntu ثم تثبيت ROS في بيئة Ubuntu.</p>
<p dir='rtl' align='right'>

> 1. قم بتنزيل إعداد [Oracle Virtual Box ](https://www.virtualbox.org/wiki/Downloads) من هذا الرابط.


> 2. قم بإنشاء Linux VM جديد واختر 64 بت
> يرجى ملاحظة أننا استخدمنا جهاز كمبيوتر محمول 64 بت. إذا كان لديك جهاز 32 بت ، فقم بتنزيل الجهاز 32 بت وتأكد من أن مربع Oracle VM هو 32 بت أيضًا 


>  3. خصص 20 جيجابايت على الأقل من مساحة القرص الصلب ، وقد خصصنا 40 جيجابايت في هذه المدونة


>  4. قم بتخصيص حجم ذاكرة افتراضية 2 جيجا بايت ، يمكنك القيام بأعلى أيضًا


>  5. في نوع ملف القرص الصلب ، حدد الخيار الأول الذي يقول صورة قرص مربع VDI الظاهري

 الصورة أدناه هي التثبيت الذي قمنا به لهذه المدونة. النقاط الحمراء هي المعايير الرئيسية التي تحدثنا عنها أعلاه.
![](https://static.wixstatic.com/media/1956d7_4b8f20f65ec14f1e93fe652b8317ecaf~mv2.jpg/v1/fill/w_871,h_290,al_c,q_80,usm_0.66_1.00_0.01/1956d7_4b8f20f65ec14f1e93fe652b8317ecaf~mv2.webp)


**_[يمكن اتباع الخطوات الموجوده في هذا الفيديو](https://www.youtube.com/watch?v=63_kPIQUPp8)_**
</p>

## <h2 dir='rtl' align='right'>تنزيل Ubuntu:</h2>
![](https://specials-images.forbesimg.com/imageserve/5e5e029e44b78400068bdcef/960x0.jpg?cropX1=198&cropX2=1719&cropY1=110&cropY2=969)

>   انقر لتحميل نظام  [Ubuntu 20.04 LTS](https://ubuntu.com/download/desktop)
  
>  اتبع التعليمات التي تظهر على الشاشة لتعيين اللغة وكلمة المرور والمنطقة الزمنية وانتظر اكتمال التثبيت.

>  اعتمادًا على الكمبيوتر المحمول وسرعة الإنترنت ، قد يستغرق ذلك بعض الوقت. لقضيتنا ، استغرق الأمر 30 دقيقة.

> أعد تشغيل إعداد Ubuntu وقم بتسجيل الدخول باستخدام كلمة المرور الخاصة بك

## <h2 dir='rtl' align='right'>💻 تثبيت ROS عبر Ubuntu:</h2>
<p dir='rtl' align='right'>
في هذا القسم ، سنقوم بتثبيت ROS على إصدار Ubuntu المثبت. يرجى التأكد من أن لديك خطة إنترنت غير محدودة أثناء المتابعة إلى الخطوة التالية.
</p>
قم بإعداد قائمة المصادر والمفاتيح عن طريق النسخ ، والصق الأمرين أدناه من سطر الأوامر

> `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu 
> $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

في حالة طلب كلمة مرور ، استخدم كلمة المرور المقدمة لتسجيل الدخول

قم بإعداد KEYS

> `sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`

قم بتحديث البرنامج بتحديث sudo. لا تخطي هذه الخطوة.

> `sudo apt update`

توفر ROS ثلاثة أنواع من التثبيت وفي هذه المدونة سنستخدم الإصدار الكامل حيث نحتاج إلى جميع ميزات ROS.

> `sudo apt install ros-noetic-desktop-full`

نحتاج الآن إلى إعداد متغيرات البيئة ونحتاج إلى أوامر على النحو التالي.

> `source /opt/ros/noetic/setup.bash`

> `echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc`

> `source ~/.bashrc`
## <h2 dir='rtl' align='right'>📚 المراجع</h2>
[http://wiki.ros.org/noetic/Installation/Ubuntu](http://wiki.ros.org/noetic/Installation/Ubuntu)

[أهم لغات البرمجة المنتظرة في المستقبل](https://madafa.sa/article/11/%D8%A3%D9%87%D9%85-%D9%84%D8%BA%D8%A7%D8%AA-%D8%A7%D9%84%D8%A8%D8%B1%D9%85%D8%AC%D8%A9-%D8%A7%D9%84%D9%85%D9%86%D8%AA%D8%B8%D8%B1%D8%A9-%D9%81%D9%8A-%D8%A7%D9%84%D9%85%D8%B3%D8%AA%D9%82%D8%A8%D9%84/?do=article&id=11&language=arabic)

[Robot Operating System in your laptop in easy steps](https://www.mierobot.com/single-post/ROS-Robot-UbuntuInstallation)
