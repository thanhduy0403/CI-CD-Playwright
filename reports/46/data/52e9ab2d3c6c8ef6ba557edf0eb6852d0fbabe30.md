# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: manage/manageCourses.spec.ts >> Manage >> Add course - Missing Name
- Location: tests/manage/manageCourses.spec.ts:10:9

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for locator('.menu-items').getByRole('button', { name: 'testing', exact: true })

```

# Page snapshot

```yaml
- generic [ref=e1]:
  - generic [ref=e3]:
    - navigation [ref=e4]:
      - generic [ref=e5]:
        - generic [ref=e6] [cursor=pointer]:
          - img "logo" [ref=e7]
          - heading "Learn Automation Courses" [level=1] [ref=e8]
        - generic [ref=e9]:
          - button "Cart" [ref=e10] [cursor=pointer]
          - generic [ref=e11]: Manage
          - img "menu" [ref=e12] [cursor=pointer]
          - generic [ref=e13]:
            - generic [ref=e14]:
              - text: Learn Automation Courses
              - img "delete" [ref=e15] [cursor=pointer]
            - generic [ref=e16]:
              - link "Home" [ref=e17] [cursor=pointer]:
                - /url: /
              - link "Practise" [ref=e19] [cursor=pointer]:
                - /url: /practise
              - button "Sign out" [ref=e21] [cursor=pointer]
    - generic [ref=e23]:
      - generic [ref=e24]:
        - heading [level=1] [ref=e25]:
          - img "manage course" [ref=e26]
          - text: Manage Courses
        - generic [ref=e27]:
          - textbox "Search by course name, instructor name or category" [ref=e28]
          - combobox [ref=e29]:
            - option "Name"
            - option "Instructor Name"
            - option "Price"
        - generic [ref=e30]:
          - button [ref=e31] [cursor=pointer]:
            - text: Delete Courses
            - img "delete" [ref=e32]
          - button [ref=e33] [cursor=pointer]:
            - text: Activate Courses
            - img "activate" [ref=e34]
          - button [ref=e35] [cursor=pointer]:
            - text: Deactivate Courses
            - img "deactivate" [ref=e36]
          - button [ref=e37] [cursor=pointer]:
            - text: Add New Course
            - img "add" [ref=e38]
      - table [ref=e40]:
        - rowgroup [ref=e41]:
          - row [ref=e42]:
            - columnheader [ref=e43]
            - columnheader "Course Name" [ref=e44]
            - columnheader "Course Price" [ref=e45]
            - columnheader "Instructor Name" [ref=e46]
            - columnheader "Start Date" [ref=e47]
            - columnheader "End Date" [ref=e48]
            - columnheader "Active" [ref=e49]
            - columnheader "Category" [ref=e50]
            - columnheader "Enroll Count" [ref=e51]
            - columnheader "Thumbnail" [ref=e52]
            - columnheader "Download" [ref=e53]
            - columnheader "Delete" [ref=e54]
        - rowgroup [ref=e55]:
          - row [ref=e56]:
            - cell [ref=e57]
            - cell "Khóa học âm tiền 1798277452995" [ref=e58]
            - cell "₹-50000" [ref=e59]
            - cell "Nguyen Van C" [ref=e61]
            - cell "12/26/2026" [ref=e62]
            - cell "1/1/2027" [ref=e63]
            - cell [ref=e64]:
              - img "activate" [ref=e65]
            - cell "JavaScript" [ref=e66]
            - cell "0" [ref=e67]
            - cell [ref=e68]:
              - img "thumbnail" [ref=e69]
            - cell [ref=e70]:
              - link [ref=e71] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f8950ff3519b2dce725d8
                - img "download" [ref=e72]
            - cell [ref=e73]
          - row [ref=e74]:
            - cell [ref=e75]
            - cell "Playwright9" [ref=e76]
            - cell "₹10000" [ref=e77]
            - cell "Test One" [ref=e79]
            - cell "4/21/2028" [ref=e80]
            - cell "7/21/2028" [ref=e81]
            - cell [ref=e82]:
              - img "activate" [ref=e83]
            - cell "testing1" [ref=e84]
            - cell "0" [ref=e85]
            - cell [ref=e86]:
              - img "thumbnail" [ref=e87]
            - cell [ref=e88]:
              - link [ref=e89] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f488aff3519b2dce70ea8
                - img "download" [ref=e90]
            - cell [ref=e91]
          - row [ref=e92]:
            - cell [ref=e93]
            - cell "Playwright6" [ref=e94]
            - cell "₹10000" [ref=e95]
            - cell "Test One" [ref=e97]
            - cell "4/21/2028" [ref=e98]
            - cell "7/21/2028" [ref=e99]
            - cell [ref=e100]:
              - img "activate" [ref=e101]
            - cell "testing1" [ref=e102]
            - cell "0" [ref=e103]
            - cell [ref=e104]:
              - img "thumbnail" [ref=e105]
            - cell [ref=e106]:
              - link [ref=e107] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f3b8aff3519b2dce70d1e
                - img "download" [ref=e108]
            - cell [ref=e109]
          - row [ref=e110]:
            - cell [ref=e111]
            - cell "Playwright7" [ref=e112]
            - cell "₹10000" [ref=e113]
            - cell "Test One" [ref=e115]
            - cell "4/21/2028" [ref=e116]
            - cell "7/21/2028" [ref=e117]
            - cell [ref=e118]:
              - img "activate" [ref=e119]
            - cell "testing1" [ref=e120]
            - cell "0" [ref=e121]
            - cell [ref=e122]:
              - img "thumbnail" [ref=e123]
            - cell [ref=e124]:
              - link [ref=e125] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f2774ff3519b2dce70cc8
                - img "download" [ref=e126]
            - cell [ref=e127]
          - row [ref=e128]:
            - cell [ref=e129]
            - cell "Cypress7" [ref=e130]
            - cell "₹10000" [ref=e131]
            - cell "Test One" [ref=e133]
            - cell "4/21/2028" [ref=e134]
            - cell "7/21/2028" [ref=e135]
            - cell [ref=e136]:
              - img "activate" [ref=e137]
            - cell "testing1" [ref=e138]
            - cell "0" [ref=e139]
            - cell [ref=e140]:
              - img "thumbnail" [ref=e141]
            - cell [ref=e142]:
              - link [ref=e143] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f26a8ff3519b2dce70ca7
                - img "download" [ref=e144]
            - cell [ref=e145]
          - row [ref=e146]:
            - cell [ref=e147]
            - cell "Cypress6" [ref=e148]
            - cell "₹10000" [ref=e149]
            - cell "Test One" [ref=e151]
            - cell "4/21/2028" [ref=e152]
            - cell "7/21/2028" [ref=e153]
            - cell [ref=e154]:
              - img "activate" [ref=e155]
            - cell "testing1" [ref=e156]
            - cell "0" [ref=e157]
            - cell [ref=e158]:
              - img "thumbnail" [ref=e159]
            - cell [ref=e160]:
              - link [ref=e161] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f1d9cff3519b2dce70c00
                - img "download" [ref=e162]
            - cell [ref=e163]
          - row [ref=e164]:
            - cell [ref=e165]
            - cell "Playwright5" [ref=e166]
            - cell "₹10000" [ref=e167]
            - cell "Test One" [ref=e169]
            - cell "4/21/2028" [ref=e170]
            - cell "7/21/2028" [ref=e171]
            - cell [ref=e172]:
              - img "activate" [ref=e173]
            - cell "testing1" [ref=e174]
            - cell "0" [ref=e175]
            - cell [ref=e176]:
              - img "thumbnail" [ref=e177]
            - cell [ref=e178]:
              - link [ref=e179] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f1d5cff3519b2dce70bc6
                - img "download" [ref=e180]
            - cell [ref=e181]
          - row [ref=e182]:
            - cell [ref=e183]
            - cell "Cypress5" [ref=e184]
            - cell "₹10000" [ref=e185]
            - cell "Test One" [ref=e187]
            - cell "4/21/2028" [ref=e188]
            - cell "7/21/2028" [ref=e189]
            - cell [ref=e190]:
              - img "activate" [ref=e191]
            - cell "testing1" [ref=e192]
            - cell "0" [ref=e193]
            - cell [ref=e194]:
              - img "thumbnail" [ref=e195]
            - cell [ref=e196]:
              - link [ref=e197] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f1c6fff3519b2dce70ba3
                - img "download" [ref=e198]
            - cell [ref=e199]
          - row [ref=e200]:
            - cell [ref=e201]
            - cell "Comp1" [ref=e202]
            - cell "₹1000" [ref=e203]
            - cell "Kanchan" [ref=e205]
            - cell "12/27/2026" [ref=e206]
            - cell "1/27/2027" [ref=e207]
            - cell [ref=e208]:
              - img "activate" [ref=e209]
            - cell "testing1" [ref=e210]
            - cell "0" [ref=e211]
            - cell [ref=e212]:
              - img "thumbnail" [ref=e213]
            - cell [ref=e214]:
              - link [ref=e215] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f1b08ff3519b2dce70a61
                - img "download" [ref=e216]
            - cell [ref=e217]
          - row [ref=e218]:
            - cell [ref=e219]
            - cell "Cypress4" [ref=e220]
            - cell "₹10000" [ref=e221]
            - cell "Test One" [ref=e223]
            - cell "4/21/2028" [ref=e224]
            - cell "7/21/2028" [ref=e225]
            - cell [ref=e226]:
              - img "activate" [ref=e227]
            - cell "testing1" [ref=e228]
            - cell "0" [ref=e229]
            - cell [ref=e230]:
              - img "thumbnail" [ref=e231]
            - cell [ref=e232]:
              - link [ref=e233] [cursor=pointer]:
                - /url: https://learn-automation.onrender.com/api/course/thumbnail/6b2f1a5fff3519b2dce709fd
                - img "download" [ref=e234]
            - cell [ref=e235]
      - button "Load More" [ref=e236] [cursor=pointer]
    - generic [ref=e238]:
      - generic [ref=e239]:
        - heading "Learn Automation By Mukesh Otwani" [level=3] [ref=e240]
        - heading "©2023 All rights reserved" [level=2] [ref=e241]
      - generic [ref=e242] [cursor=pointer]:
        - link [ref=e243]:
          - /url: https://youtube.com/MukeshOtwani
        - link [ref=e247]:
          - /url: https://twitter.com/MukeshOtwani
        - link [ref=e250]:
          - /url: https://www.linkedin.com/in/mukesh-otwani-93631b99/
        - link [ref=e253]:
          - /url: https://www.facebook.com/groups/256655817858291
  - dialog [ref=e257]:
    - generic [ref=e258]:
      - generic [ref=e259]:
        - generic [ref=e260]: Add New Course
        - button "Close" [ref=e261] [cursor=pointer]
      - generic [ref=e262]:
        - heading "Thumbnail" [level=3] [ref=e263]
        - button "Choose File" [ref=e264]
        - heading "Course Name" [level=3] [ref=e265]
        - textbox [ref=e266]
        - heading "Description" [level=3] [ref=e267]
        - textbox [ref=e268]: Khóa học test
        - generic [ref=e269]:
          - generic [ref=e270]:
            - heading "Instructor" [level=3] [ref=e271]
            - textbox [ref=e272]: Nguyen Van B
          - generic [ref=e273]:
            - heading "Price" [level=3] [ref=e274]
            - textbox [ref=e275]: "100000"
        - generic [ref=e276]:
          - generic [ref=e277]:
            - heading "Starts From" [level=3] [ref=e278]
            - textbox [ref=e281]: 12/27/2026
          - generic [ref=e282]:
            - heading "Ends On" [level=3] [ref=e283]
            - textbox [ref=e286]: 01/01/2027
        - generic [ref=e288]:
          - heading "Permanent" [level=3] [ref=e289]
          - checkbox [checked] [ref=e290]
        - heading "Category" [level=3] [ref=e291]
        - button [active] [ref=e292] [cursor=pointer]:
          - generic [ref=e293]:
            - text: Select Category
            - img "select category" [ref=e294]
        - generic [ref=e295]:
          - button "testing1" [ref=e296] [cursor=pointer]
          - button "JavaScript" [ref=e297] [cursor=pointer]
          - button "JAVA" [ref=e298] [cursor=pointer]
          - button "Selenium" [ref=e299] [cursor=pointer]
          - button "PLayWright by clawss" [ref=e300] [cursor=pointer]
          - button "Automation1234" [ref=e301] [cursor=pointer]
      - generic [ref=e302]:
        - button "Cancel" [ref=e303] [cursor=pointer]
        - button "Save" [ref=e304] [cursor=pointer]
```

# Test source

```ts
  3   | class Managemnt {
  4   |   readonly page: Page;
  5   |   readonly title: Locator;
  6   |   readonly inputSearch: Locator;
  7   |   // modal thêm course
  8   |   readonly addNewCourse: Locator;
  9   |   readonly modalTitle: Locator;
  10  |   // nhập thông tin vào form
  11  |   readonly thumbnail: Locator;
  12  |   readonly course_Name: Locator;
  13  |   readonly description: Locator;
  14  |   readonly instructor: Locator;
  15  |   readonly price: Locator;
  16  |   readonly starts_From: Locator;
  17  |   readonly ends_On: Locator;
  18  |   readonly permanent: Locator;
  19  |   // Dropdown category
  20  |   readonly categoryBtn: Locator;
  21  |   readonly categoryMenu: Locator;
  22  |   readonly btnSave: Locator;
  23  |   // thông báo lỗi khi tạo thất bại
  24  |   readonly errorMessage: Locator;
  25  |   constructor(page: Page) {
  26  |     this.page = page;
  27  |     this.title = page.getByRole("heading", {
  28  |       name: /Manage Courses/,
  29  |     });
  30  |     // tìm đến input search
  31  |     this.inputSearch = page.getByPlaceholder(
  32  |       "Search by course name, instructor name or category",
  33  |     );
  34  |     // button thêm mới
  35  |     this.addNewCourse = page.getByRole("button", { name: "Add New Course" });
  36  |     this.modalTitle = page.locator(".modal-title", {
  37  |       hasText: "Add New Course",
  38  |     });
  39  |     // nhập thông tin courses vào modal
  40  |     this.thumbnail = page.locator('input[type="file"]'); // Không cần id, dùng type="file" là đủ
  41  |     this.course_Name = page.locator("#name");
  42  |     this.description = page.locator("#description");
  43  |     this.instructor = page.locator("#instructorNameId");
  44  |     this.price = page.locator("#price");
  45  |     this.starts_From = page.locator('input[name="startDate"]');
  46  |     this.ends_On = page.locator('input[name="endDate"]');
  47  |     this.permanent = page.locator("#isPermanent");
  48  |     // Dropdown Category
  49  |     this.categoryBtn = page.locator(".menu-btn");
  50  |     this.categoryMenu = page.locator(".menu-items");
  51  |     // button save
  52  |     this.btnSave = page.getByRole("button", { name: "Save" });
  53  |     // thông báo lỗi
  54  |     this.errorMessage = page.getByText("Please fill all the fields");
  55  |   }
  56  |   async searchData(inputSearch: string) {
  57  |     await this.inputSearch.fill(inputSearch);
  58  |   }
  59  |   async clickAddNewCourse() {
  60  |     await this.addNewCourse.click();
  61  |   }
  62  |   async expectModalAddCourse() {
  63  |     await expect(this.modalTitle).toBeVisible();
  64  |   }
  65  |   // xử lý form (truyền từng tham số)
  66  |   async fillCourseFrom(
  67  |     thumbnail: string,
  68  |     courseName: string,
  69  |     description: string,
  70  |     instructor: string,
  71  |     price: string,
  72  |     startsFrom: string,
  73  |     endsOn: string,
  74  |     permanent: boolean,
  75  |     category: string,
  76  |   ) {
  77  |     // upload file
  78  |     if (thumbnail) {
  79  |       await this.thumbnail.setInputFiles(thumbnail);
  80  |     }
  81  |     // điền text vào form
  82  |     await this.course_Name.fill(courseName);
  83  |     await this.description.fill(description);
  84  |     await this.instructor.fill(instructor);
  85  |     await this.price.fill(price);
  86  |     // điền date
  87  |     await this.starts_From.fill(startsFrom);
  88  |     // await this.starts_From.press(startsFrom);
  89  |     await this.ends_On.fill(endsOn);
  90  |     // await this.ends_On.press(endsOn);
  91  |     // checkbox
  92  |     if (permanent) {
  93  |       await this.permanent.check();
  94  |     } else {
  95  |       await this.permanent.uncheck();
  96  |     }
  97  |     // category
  98  |     if (category) {
  99  |       await this.categoryBtn.click();
  100 |       await expect(this.categoryMenu).toBeVisible();
  101 |       await this.categoryMenu
  102 |         .getByRole("button", { name: category, exact: true })
> 103 |         .click();
      |          ^ Error: locator.click: Test timeout of 30000ms exceeded.
  104 |     }
  105 |   }
  106 |   async clickSave() {
  107 |     await this.btnSave.click();
  108 |   }
  109 |   // đóng modal khi tạo thành công
  110 |   async expectModalClosed() {
  111 |     await expect(this.modalTitle).toBeHidden();
  112 |   }
  113 |   // Thông báo khi tạo thất bại
  114 |   async expectErrorMessageVisible() {
  115 |     await expect(this.errorMessage).toBeVisible();
  116 |   }
  117 | }
  118 | 
  119 | export default Managemnt;
  120 | 
```