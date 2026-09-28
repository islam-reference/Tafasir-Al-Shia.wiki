

<div dir="rtl">

### 🛠 لتشغيل الملف التنفيذي المناسب على نظام Linux، اتبع الخطوات التالية:

1. اجعل الملف التنفيذي قابلاً للتشغيل:

<div dir="ltr">

```bash
sudo chmod +x /Tafasir-Al-Shia-Linux
```

</div>

2. قم بتحرير ملف مصادر APT باستخدام محرر النصوص المفضل لديك (مثل `nano`):

<div dir="ltr">

```bash
sudo nano /etc/apt/sources.list
```

</div>

3. أضف السطر التالي إلى نهاية الملف (إذا لم يكن موجودًا مسبقًا):

<div dir="ltr">

```
deb http://gb.archive.ubuntu.com/ubuntu jammy main
```

</div>

4. احفظ الملف وأغلق المحرر (في `nano` اضغط `Ctrl+O` ثم `Enter`، ثم `Ctrl+X`).

5. حدّث قائمة الحزم وأصلح أي مراجع مفقودة:

<div dir="ltr">

```bash
sudo apt update --fix-missing
```

</div>

6. قم بتثبيت الحزم المطلوبة:

<div dir="ltr">

```bash
sudo apt install libwebkit2gtk-4.1-0
sudo apt install build-essential
sudo apt install libgtk-3-dev
sudo apt install libwebkit2gtk-4.0-dev
```

</div>

7. شغّل التطبيق:

<div dir="ltr">

```bash
sudo ./Tafasir-Al-Shia-Linux
```

</div>

8. لتشغيل التطبيق مرة أخرى لاحقًا، فقط قم بعمل:

<div dir="ltr">

```bash
sudo ./Tafasir-Al-Shia-Linux
```

</div>

</div>



---
### 🛠 To run the appropriate  executable on Linux do the following:

1. Make the application executable:

```bash
sudo chmod +x /Tafasir-Al-Shia-Linux
```

2. Edit the APT sources list using your preferred text editor (e.g. `nano`):

```bash
sudo nano /etc/apt/sources.list
```

3. Add the following line to the end of the file (if it’s not already there):

```
deb http://gb.archive.ubuntu.com/ubuntu jammy main
```

4. Save the file and exit the editor (in `nano`, press `Ctrl+O` then `Enter`, followed by `Ctrl+X`).

5. Update the package list and fix any missing references:

```bash
sudo apt update --fix-missing
```

6. Install the required dependencies:

```bash
sudo apt install libwebkit2gtk-4.1-0
sudo apt install build-essential
sudo apt install libgtk-3-dev
sudo apt install libwebkit2gtk-4.0-dev
```

7. Run the application:

```bash
sudo ./Tafasir-Al-Shia-Linux
```

8. To run the app again later, use the same command:

```bash
sudo ./Tafasir-Al-Shia-Linux
```




