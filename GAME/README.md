# GAME – مشروع Godot

هذا المجلد مخصص لمشروع اللعبة القابل للتشغيل.

## موضع المشروع
يجب أن يكون ملف `project.godot` مباشرة داخل هذا المجلد:
```text
khem/
└── GAME/
    └── project.godot
```
لا تنشئ مجلداً آخر باسم GAME داخل هذا المجلد.

## التقنية
- Godot 4.x Standard
- GDScript
- Renderer: Forward+ كبداية، ويُراجع حسب أداء الجهاز واحتياجات الرسوم.

## هيكل مستهدف يتكون تدريجياً
```text
GAME/
├── project.godot
├── scenes/
│   ├── main/
│   ├── world/
│   ├── buildings/
│   └── ui/
├── scripts/
│   ├── core/
│   ├── economy/
│   ├── world/
│   ├── settlement/
│   ├── buildings/
│   └── ui/
├── data/
│   └── resources/
├── assets/
│   ├── models/
│   ├── textures/
│   ├── materials/
│   └── audio/
└── tests/
```

لا يلزم إنشاء كل المجلدات دفعة واحدة. سنضيف كل مجلد عند بدء المهمة المرتبطة به.

## أول هدف
إنشاء مشروع Godot فارغ في هذا المجلد وتشغيله بنجاح قبل البدء في البرمجة.