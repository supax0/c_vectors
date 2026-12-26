<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# سي متجهات

**ترويسات سي لتعليمات المتجهات والمعالج في x86 وARM**

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تحوي الحزمة ترويسات سي التي تسمي تعليمات المعالج دوال، كما هي في مشروع LLVM دون تعديل. ويحتاجها كل ملف سي يضم `<immintrin.h>` أو `<arm_neon.h>` أو أخواتهما.

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add c_vectors
```

</div>

يكفي أن تكون الحزمة بين اعتماديات المشروع: يجد السلطان ملفاتها حين يترجم سي، ولا يستورد البرنامج منها شيئا باسمها.

## المحتوى

| الدليل | المحتوى |
|---|---|
| `include/` | ترويسات x86 من MMX إلى AVX10.2 وAMX، وترويسات ARM: NEON وSVE وSME وMVE وACLE |

## ملاحظات

- إصدار الحزمة هو إصدار المترجم: ترويساتها مكتوبة للدوال المدمجة التي يعرفها.

## الترخيص

[رخصة أباتشي 2.0 باستثناءات LLVM](LICENSE)

</div>
