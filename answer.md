# Lab L3 · answers.md (TH)

ชื่อ-สกุล: นัฐกรณ์ ไพรพฤกษ์
รหัสนักศึกษา: 67104638 
ลิงก์ repo: https://github.com/xZhyNeptune/lab03_register

## Q1 · Requirement → โค้ด

เลือก AC หนึ่งข้อจาก AC3–AC5 ชี้บรรทัดใน `validators.dart` ที่ทำให้ผ่าน และบอกว่า test ใด (ชื่อ test หรือแถวในตาราง) ตรวจ AC นั้น ถ้า requirement เปลี่ยนเป็น “รหัส 8 หลักพอดี” ต้องแก้ตรงไหน?
-AC3 เรื่องความยาวของ Student ID ซึ่งตรงกับบรรทัด if (text.length < 7 || text.length > 10) return 'Must be 7-10 digits'; ในฟังก์ชัน validateStudentId ไฟล์ lib/validators.dart โดยตัวที่ตรวจ AC นี้คือแถว AC3 ในตารางทดสอบเช็กความยาวใน test/validators_test.dart ถ้าเปลี่ยนเป็น รหัส 8 หลักพอดี ต้องแก้เงื่อนไขบรรทัดนั้นเป็น if (text.length != 8) return 'Must be 8 digits';

## Q2 · Event flow

ไล่ตั้งแต่กด Register จนเห็น SnackBar มีอะไรทำงานตามลำดับ? ทำไม `_count++` ต้องอยู่ใน `setState` แต่การแสดง SnackBar ไม่ต้อง?
wdw
-พอกดปุ่ม Register โค้ดจะเรียก _register() แล้วใช้ _formKey.currentState!.validate() เช็กทุกช่องก่อน ถ้ามีช่องไหนผิดก็จะเด้งออกทันที แต่ถ้าถูกหมดจะตัดช่องว่างของชื่อกับรหัส จากนั้นเรียก setState(() => _count++) เพื่อเพิ่มเลขตัวนับและสั่งให้หน้าจอวาดใหม่ แล้วค่อยเด้ง SnackBar แจ้งเตือนพร้อมล้างข้อมูลในช่องกรอกทั้งหมด เหตุผลที่ _count++ ต้องอยู่ใน setState เพราะตัวเลขนี้โชว์อยู่บนหน้าจอ ถ้าไม่สั่ง setState ตัวเลขบนจอจะไม่อัปเดต ส่วน SnackBar เป็นแถบเด้งแยกต่างหากจึงเรียกโชว์ได้เลยโดยไม่ต้องอยู่ใน setState

## Q3 · ลำดับการตรวจและค่าขอบ

ทำไม `validateStudentId` ตรวจ ว่าง → ตัวเลข → ความยาว ตามลำดับนี้? เลือกค่าขอบ 2 ค่าของ Year และ 2 ค่าของ Student ID ที่คุณทดสอบ แล้วบอกว่าทำไมเลือกค่านั้น
-ใน validateStudentId ต้องเช็ก ว่าง → ตัวเลข → ความยาว เรียงตามนี้เพื่อดักข้อผิดพลาดพื้นฐานก่อน คนใช้จะได้ข้อความแจ้งเตือนที่ตรงจุดที่สุด (เช่น ถ้ายังไม่ได้พิมพ์อะไรก็ควรขึ้น 'Required' ไม่ใช่ไปบอกว่าหลักไม่ครบ) ส่วนค่าขอบที่เลือกมาทดสอบคือ Year ที่ค่า 0 กับ 1 เพราะเป็นจุดตัดขอบล่างระหว่างค่าที่ผิดกับค่าแรกที่ผ่านเกณฑ์ และ Student ID ที่ความยาว 6 หลักกับ 7 หลัก เพราะเป็นจุดตัดขอบล่างระหว่างสั้นเกินไปกับผ่านขั้นต่ำพอดี

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | แสดงข้อความ “Required” ใต้ทั้ง 4 ช่อง ไม่มี SnackBar และตัวนับไม่เพิ่ม |
| AC2 | Name “  Nok  ” ช่องอื่นถูก | SnackBar “Registered: Nok (6612345)” | แสดง SnackBar ที่ตัดช่องว่างชื่อและรหัสแล้ว |
| AC3 | Student ID “66a2345” | “Digits only” | แสดงข้อความ “Digits only” ใต้ช่อง Student ID |
| AC3 | Student ID “661234” (6 หลัก) | “Must be 7–10 digits” | แสดงข้อความ “Must be 7-10 digits” ใต้ช่อง Student ID |
| AC4 | Email “nok@mail” | “Invalid email” | แสดงข้อความ “Invalid email” ใต้ช่อง Email |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | แสดงข้อความ “Must be 1-8” ทั้งเมื่อกรอก 0 และ 9 |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | ผ่าน ไม่มีข้อความ error ใต้ช่อง Year |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” | แสดง SnackBar ช่องกรอกทั้ง 4 ช่องถูกล้างว่าง และตัวนับอัปเดต |

## การใช้ AI
(ใช้ AI ไหม ตัวไหน ใช้ทำอะไร · ไม่ใช้ เขียนว่า “ไม่ใช้”)
-ใช้ในการช่วยแก้บัค ตรวจงานว่ายังต้องทำอะไรอีกไหมครบตามรายละเอียดใน google classroom ยัง ช่วย comit และแปลคำตอบเป็นภาษาอังกฤษ

---

# Lab L3 · answers.md (EN)

Name: Natthakon Phaiphuek
Student ID: 67104638
Repo link: https://github.com/xZhyNeptune/lab03_register

## Q1 · Requirement → code
Pick one of AC3–AC5. Point at the line in `validators.dart` that satisfies it, and say which test (test name or table row) checks it. If the requirement became “exactly 8 digits”, what would you change?

- AC3 regarding the Student ID length, which is satisfied by the line `if (text.length < 7 || text.length > 10) return 'Must be 7-10 digits';` inside `validateStudentId` in `lib/validators.dart`. This is verified by the AC3 row in the test table and the length unit test in `test/validators_test.dart`. If the requirement became “exactly 8 digits”, I would change that condition to `if (text.length != 8) return 'Must be 8 digits';`.

## Q2 · Event flow
Trace what runs, in order, from tapping Register to seeing the SnackBar. Why must `_count++` be inside `setState`, while showing the SnackBar does not need it?

- When tapping Register, `_register()` is called and first runs `_formKey.currentState!.validate()` to check all fields—if any field fails, it exits immediately. If all fields are valid, it trims the name and student ID, calls `setState(() => _count++)` to increment the counter and rebuild the UI, displays the SnackBar via `ScaffoldMessenger`, and clears all four text fields. `_count++` must be inside `setState` because the counter is displayed in the widget tree, so Flutter needs to rebuild the screen to update the number, whereas the SnackBar is a separate overlay managed by `ScaffoldMessenger` and can be shown directly without rebuilding the form's state.

## Q3 · Order of checks and boundaries
Why does `validateStudentId` check empty → digits → length in this order? Name 2 boundary values for Year and 2 for Student ID that you tested, and say why you chose them.

- `validateStudentId` checks empty → digits → length in this order to catch the most basic errors first so the user gets the clearest message (e.g., an empty field should show `'Required'` rather than a length error, and non-numeric input should show `'Digits only'` before checking length). For Year, I tested `0` and `1` because they sit right on the lower boundary between an invalid input (`0`) and the first valid year (`1`). For Student ID, I tested lengths of `6` digits and `7` digits because they sit right on the lower boundary between too short (`6`) and the minimum valid length (`7`).

## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| AC1 | all fields empty, tap Register | “Required” ×4, no SnackBar | “Required” ×4, no SnackBar, counter stayed 0 |
| AC2 | Name “  Nok  ”, the rest valid | SnackBar “Registered: Nok (6612345)” | SnackBar “Registered: Nok (6612345)” (trimmed) |
| AC3 | Student ID “66a2345” | “Digits only” | “Digits only” shown under Student ID |
| AC3 | Student ID “661234” (6 digits) | “Must be 7–10 digits” | “Must be 7-10 digits” shown under Student ID |
| AC4 | Email “nok@mail” | “Invalid email” | “Invalid email” shown under Email |
| AC5 | Year 0, then 9 | “Must be 1–8” for both | “Must be 1-8” shown for both 0 and 9 |
| AC5 | Year 1, then 8 | accepted, no error | Accepted, no error shown |
| AC6 | all fields valid, tap Register | SnackBar, fields empty, “Registered: 1” | SnackBar shown, all fields cleared, “Registered: 1” |

## AI use
- Used to help fix bugs, check if anything else needs to be done, ensure everything is complete according to the details in Google Classroom, assist with comiting, and translate answers into English.