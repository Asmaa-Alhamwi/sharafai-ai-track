# Week 01 – Prompt Engineering
## Lab: توثيق حل تمرينين باستخدام إطار T-C-R-E-I

**التمرينان المختاران:**
1. Exercise 1 — OOP & Refactoring.
2. Exercise 4 — Algorithm Efficiency (Two Sum).

> تم اختيار التمرينين من قسم التطبيق العملي (Lab) في ورقة Session 1. يتضمن كل تمرين الأمر الضعيف، والأمر المحسّن وفق T-C-R-E-I، وملخص الحل، والمقارنة، والتقييم والتحسين.

---

# Exercise 1 — OOP & Refactoring


## 2. الكود الأصلي

الملف: `ex1_oop_salaries.py`

```python
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
```
.

## 3. الأمر الضعيف (Weak Prompt)

```text
حوّل هذا الكود إلى OOP.
```



## 4. الأمر المحسّن وفق T-C-R-E-I

### T — Task (المهمة والدور)

أنت مهندس جودة أكواد متخصص في Python وObject-Oriented Programming. أعد هيكلة كود الرواتب المرفق إلى تصميم OOP نظيف وقابل للتوسع.

### C — Context (السياق والقيود)

التزم بالمتطلبات التالية:
1. تطبيق مبدأ المسؤولية الواحدة (Single Responsibility Principle).
2. إنشاء صنف أساسي مجرد باستخدام `ABC` و`abstractmethod`.
3. تعريف الدالة المجردة `calculate_salary()` في الصنف الأساسي.
4. إنشاء `FullTimeEmployee` و`PartTimeEmployee`، مع إعادة تعريف `calculate_salary()` في كل منهما.
5. استخدام Polymorphism بحيث يتم حساب الرواتب دون الحاجة إلى شروط `if/else` حسب نوع الموظف داخل دالة معالجة الموظفين.
6. يجب أن يكون من الممكن إضافة نوع موظف جديد بإنشاء صنف جديد يرث من الصنف الأساسي، دون تعديل كود معالجة الموظفين الحالي.
7. المحافظة على قواعد الحساب والنتائج الأصلية:
   - الموظف بدوام كامل: `hours * 25 + 500`.
   - الموظف بدوام جزئي: `hours * 20`.
8. استخدام Python Standard Library فقط.

### R — References (المراجع والأمثلة)

استخدم البيانات التالية:

| Name | Type | Hours |
|---|---|---:|
| Ahmad | FullTime | 160 |
| Sarah | PartTime | 80 |
| Omar | FullTime | 150 |

النتائج الأصلية التي يجب المحافظة عليها:

| Employee | Salary |
|---|---:|
| Ahmad | 4500 |
| Sarah | 1600 |
| Omar | 4250 |

### E — Evaluate (التقييم)

قبل تقديم الحل، تحقق من:
- وجود Abstract Base Class.
- تطبيق الوراثة وإعادة تعريف `calculate_salary()`.
- عدم وجود شروط تحدد نوع الموظف داخل دالة معالجة الرواتب.
- مطابقة الرواتب للنتائج الأصلية.
- إمكانية إضافة نوع موظف جديد دون تعديل دالة معالجة الموظفين.

### I — Iterate (التكرار والتحسين)

راجع التصميم، وإذا وجدت أن حساب الرواتب أو عرض النتائج يجمع مسؤوليات مختلفة، افصل المسؤوليات. أصلح أي مخالفة للقيود، ثم اعرض الكود النهائي كاملاً وجدولاً يوضح النتائج.

## 5. الحل الناتج عن الأمر المحسّن

```python
from abc import ABC, abstractmethod


class Employee(ABC):
    def __init__(self, name, hours):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self):
        pass


class FullTimeEmployee(Employee):
    def calculate_salary(self):
        return self.hours * 25 + 500


class PartTimeEmployee(Employee):
    def calculate_salary(self):
        return self.hours * 20


def display_salaries(employees):
    for employee in employees:
        print(employee.name, employee.calculate_salary())


employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150)
]

display_salaries(employees)
```

### الناتج

```text
Ahmad 4500
Sarah 1600
Omar 4250
```

### مثال على إضافة نوع موظف جديد

يمكن إضافة صنف جديد دون تعديل `Employee` أو أصناف الموظفين السابقة أو دالة `display_salaries`:

```python
class InternEmployee(Employee):
    def calculate_salary(self):
        return self.hours * 10


employees.append(InternEmployee("Lina", 60))
display_salaries(employees)
```

سيُضاف الموظف الجديد ويُحسب راتبه من خلال الواجهة نفسها (`calculate_salary`).

## 6. مقارنة الأمرين والردين

| جانب المقارنة | الأمر الضعيف | الأمر المحسّن |
|---|---|---|
| تحديد الدور | غير موجود | مهندس جودة أكواد Python |
| تحديد التصميم | طلب OOP بشكل عام | ABC وInheritance وPolymorphism |
| المسؤولية الواحدة | غير محددة | فصل حساب الراتب عن عرض النتائج |
| قابلية التوسع | غير مضمونة | إضافة صنف جديد دون تعديل دالة المعالجة |
| المحافظة على النتائج | غير مذكورة | تحديد النتائج الأصلية صراحةً |
| التحقق | لا توجد اختبارات محددة | قائمة تحقق واضحة |



---

# Exercise 4 — Algorithm Efficiency (Two Sum)


## 2. الكود الأصلي

الملف: `ex4_two_sum.py`

```python
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))
```


## 3. الأمر الضعيف (Weak Prompt)

```text
سرّع هذا الكود.
```

## 4. الأمر المحسّن وفق T-C-R-E-I

### T — Task (المهمة والدور)

أنت مهندس برمجيات متخصص في Python وتصميم الخوارزميات وتحليل التعقيد الزمني. حسّن دالة `two_sum` لتعيد فهرسي عنصرين مجموعهما يساوي `target`.

### C — Context (السياق والقيود)

التزم بالقيود التالية:
1. تحقيق تعقيد زمني `O(N)` في المتوسط.
2. استخدام `dict` (Hash Map) لتخزين الأرقام التي تمت معالجتها مع فهارسها.
3. تنفيذ الحل بمرور واحد فقط على القائمة.
4. عدم استخدام حلقات متداخلة للبحث عن الزوج.
5. المحافظة على اسم الدالة `two_sum` ومعاملاتها `nums` و`target`.
6. إرجاع فهرسي العنصرين على شكل قائمة `[i, j]`.
7. إرجاع `None` إذا لم يوجد حل.
8. عدم استخدام العنصر نفسه مرتين، حتى لو كان الرقم المطلوب مكرراً
**R – References (المراجع)**

اعتمد على الكود الأصلي، وحافظ على سلوكه من حيث إرجاع الفهارس وليس القيم.

**E – Evaluate (التقييم)**

اختبر الحالات التالية: قائمة فارغة، عدم وجود حل، أرقام سالبة، تكرار نفس الرقم، وحالة عادية. استخدم `assert`، واشرح التعقيد الزمني والمكاني.

**I – Iterate (التكرار والتحسين)**

راجع الحل وتأكد من نجاح جميع الاختبارات وتحقيق التعقيد الزمني \(O(N)\). إذا وجدت مشكلة، أصلحها ثم أعد الاختبارات.

**صيغة الإخراج:** الكود المحسّن كاملاً، جدول مقارنة، اختبارات `assert` والنتائج المتوقعة.

### 3. الحل المحسّن باستخدام Dictionary

```python
def two_sum(nums, target):
    seen = {}

    for i, num in enumerate(nums):
        complement = target - num

        if complement in seen:
            return [seen[complement], i]

        seen[num] = i

    return None
```

### 4. اختبارات Assert

```python
# Test 1: Empty List
assert two_sum([], 9) is None

# Test 2: No Solution
assert two_sum([1, 2, 3], 10) is None

# Test 3: Negative Numbers
assert two_sum([-3, 4, -1, 6], 3) == [0, 3]

# Test 4: Duplicate Numbers
assert two_sum([3, 3], 6) == [0, 1]

# Test 5: Normal Case
assert two_sum([2, 7, 11, 15], 9) == [0, 1]

print("All tests passed successfully!")
```

النتيجة المتوقعة:

```text
All tests passed successfully!
```

### 5. جدول المقارنة

| وجه المقارنة | الحل القديم | الحل الجديد |
|---|---|---|
| بنية البيانات | قائمة (List) | قاموس (Dictionary) |
| عدد الحلقات | حلقتان متداخلتان | حلقة واحدة |
| طريقة البحث | مقارنة كل عنصر بالعناصر التالية | البحث عن الرقم المكمل (Complement) |
| التعقيد الزمني | \(O(N^2)\) | \(O(N)\) في المتوسط |
| التعقيد المكاني | \(O(1)\) | \(O(N)\) |

### 6. التقييم والتحسين (Evaluate → Iterate)

- البحث في القاموس يستغرق زمناً متوسطاً \(O(1)\) لكل دورة.
- المرور مرة واحدة يجعل التعقيد الزمني الكلي \(O(N)\) في المتوسط.
- قد يحتاج القاموس إلى مساحة إضافية \(O(N)\).
- يجب البحث عن المكمل قبل تخزين الرقم الحالي حتى لا يُستخدم العنصر نفسه مرتين.
