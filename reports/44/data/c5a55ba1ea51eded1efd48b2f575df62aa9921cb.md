# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: auth/register.spec.ts >> Register >> Register - Empty Email and Password
- Location: tests/auth/register.spec.ts:15:9

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.check: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByLabel('testing', { exact: true })

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - navigation [ref=e4]:
    - generic [ref=e5]:
      - generic [ref=e6] [cursor=pointer]:
        - img "logo" [ref=e7]
        - heading "Learn Automation Courses" [level=1] [ref=e8]
      - generic [ref=e9]:
        - img "menu" [ref=e10] [cursor=pointer]
        - generic [ref=e11]:
          - generic [ref=e12]:
            - text: Learn Automation Courses
            - img "delete" [ref=e13] [cursor=pointer]
          - generic [ref=e14]:
            - link "Home" [ref=e15] [cursor=pointer]:
              - /url: /
            - link "Practise" [ref=e17] [cursor=pointer]:
              - /url: /practise
            - button "Log in" [ref=e19] [cursor=pointer]
  - generic [ref=e21]:
    - generic [ref=e24]:
      - heading "Sign Up" [level=2] [ref=e25]
      - textbox "Name" [ref=e26]: Thanh Duy
      - textbox "Email" [ref=e27]
      - textbox "Password must be atleast 6 characters" [active] [ref=e28]:
        - /placeholder: Password
      - heading "Interests" [level=4] [ref=e29]
      - generic [ref=e30]:
        - generic [ref=e31]:
          - checkbox "testing1" [ref=e33]
          - generic [ref=e34]: testing1
        - generic [ref=e35]:
          - checkbox "JavaScript" [ref=e37]
          - generic [ref=e38]: JavaScript
        - generic [ref=e39]:
          - checkbox "JAVA" [ref=e41]
          - generic [ref=e42]: JAVA
        - generic [ref=e43]:
          - checkbox "Selenium" [ref=e45]
          - generic [ref=e46]: Selenium
      - heading "Gender" [level=4] [ref=e47]
      - generic [ref=e48]:
        - generic [ref=e49]:
          - radio [checked] [ref=e50]
          - generic [ref=e51]: Male
        - generic [ref=e52]:
          - radio [ref=e53]
          - generic [ref=e54]: Female
      - generic [ref=e55]:
        - heading "State:" [level=4] [ref=e56]
        - combobox [ref=e57]:
          - option "Andhra Pradesh"
          - option "Arunachal Pradesh"
          - option "Assam"
          - option "Bihar"
          - option "Chhattisgarh"
          - option "Goa"
          - option "Gujarat"
          - option "Haryana"
          - option "Himachal Pradesh"
          - option "Jammu and Kashmir"
          - option "Jharkhand"
          - option "Karnataka"
          - option "Kerala"
          - option "Madhya Pradesh"
          - option "Maharashtra"
          - option "Manipur"
          - option "Meghalaya"
          - option "Mizoram"
          - option "Nagaland"
          - option "Odisha"
          - option "Punjab"
          - option "Rajasthan"
          - option "Sikkim"
          - option "Tamil Nadu"
          - option "Telangana"
          - option "Tripura"
          - option "Uttarakhand"
          - option "Uttar Pradesh"
          - option "West Bengal"
          - option "Andaman and Nicobar Islands"
          - option "Chandigarh"
          - option "Dadra and Nagar Haveli"
          - option "Daman and Diu"
          - option "Delhi"
          - option "Lakshadweep"
          - option "Puducherry"
      - generic [ref=e58]:
        - heading "Hobbies:" [level=4] [ref=e59]
        - listbox [ref=e60]:
          - option "Playing" [ref=e61]
          - option "Reading" [ref=e62]
          - option "Swimming" [ref=e63]
          - option "Singing" [ref=e64]
          - option "Dancing" [ref=e65]
      - button "Sign up" [disabled] [ref=e66]
      - link "Already a user? Login" [ref=e67] [cursor=pointer]:
        - /url: /login
    - img "Login" [ref=e69]
  - generic [ref=e71]:
    - generic [ref=e72]:
      - heading "Learn Automation By Mukesh Otwani" [level=3] [ref=e73]
      - heading "©2023 All rights reserved" [level=2] [ref=e74]
    - generic [ref=e75] [cursor=pointer]:
      - link [ref=e76]:
        - /url: https://youtube.com/MukeshOtwani
      - link [ref=e80]:
        - /url: https://twitter.com/MukeshOtwani
      - link [ref=e83]:
        - /url: https://www.linkedin.com/in/mukesh-otwani-93631b99/
      - link [ref=e86]:
        - /url: https://www.facebook.com/groups/256655817858291
```

# Test source

```ts
  1   | import { Page, expect, Locator } from "@playwright/test";
  2   | 
  3   | class RegisterPage {
  4   |   readonly page: Page;
  5   | 
  6   |   readonly title: Locator;
  7   |   readonly inputName: Locator;
  8   |   readonly inputEmail: Locator;
  9   |   readonly inputPassword: Locator;
  10  |   readonly choiceInterests: Locator;
  11  |   readonly choiceGender: Locator;
  12  |   readonly selectState: Locator;
  13  |   readonly choiceHobbies: Locator;
  14  |   readonly signupButton: Locator;
  15  | 
  16  |   constructor(page: Page) {
  17  |     this.page = page;
  18  | 
  19  |     this.title = page.getByRole("heading", {
  20  |       name: /Sign Up/,
  21  |     });
  22  | 
  23  |     this.inputName = page.getByPlaceholder("Name");
  24  |     this.inputEmail = page.getByPlaceholder("Email");
  25  |     this.inputPassword = page.getByPlaceholder("Password");
  26  | 
  27  |     this.choiceInterests = page.locator(
  28  |       '.interests-div input[type="checkbox"]',
  29  |     );
  30  | 
  31  |     this.choiceGender = page.locator('.genders-div input[type="radio"]');
  32  | 
  33  |     this.selectState = page.locator("#state");
  34  | 
  35  |     this.choiceHobbies = page.locator("#hobbies");
  36  | 
  37  |     this.signupButton = page.getByRole("button", {
  38  |       name: "Sign up",
  39  |     });
  40  |   }
  41  | 
  42  |   async enterRegisterForm(
  43  |     name: string,
  44  |     email: string,
  45  |     password: string,
  46  |     interests: string[],
  47  |     gender: string,
  48  |     state: string,
  49  |     hobbies: string,
  50  |   ) {
  51  |     // Name
  52  |     await this.inputName.fill(name);
  53  | 
  54  |     // Email
  55  |     await this.inputEmail.fill(email);
  56  | 
  57  |     // Password
  58  |     await this.inputPassword.fill(password);
  59  | 
  60  |     // Interests
  61  |     for (const interest of interests) {
  62  |       await this.page
  63  |         .getByLabel(interest, {
  64  |           exact: true,
  65  |         })
> 66  |         .check();
      |          ^ Error: locator.check: Test timeout of 30000ms exceeded.
  67  |     }
  68  | 
  69  |     // Gender
  70  |     if (gender) {
  71  |       await this.page
  72  |         .locator(`.genders-div input[type="radio"][value="${gender}"]`)
  73  |         .check();
  74  |     }
  75  | 
  76  |     // State
  77  |     if (state) {
  78  |       await this.selectState.selectOption({
  79  |         label: state,
  80  |       });
  81  |     }
  82  | 
  83  |     // Hobbies
  84  |     if (hobbies) {
  85  |       await this.choiceHobbies.selectOption({
  86  |         label: hobbies,
  87  |       });
  88  |     }
  89  |   }
  90  | 
  91  |   async expectSignupButtonEnabled() {
  92  |     await expect(this.signupButton).toBeEnabled();
  93  |   }
  94  | 
  95  |   async expectSignupButtonDisabled() {
  96  |     await expect(this.signupButton).toBeDisabled();
  97  |   }
  98  | 
  99  |   async clickSignup() {
  100 |     await this.signupButton.click();
  101 |   }
  102 | }
  103 | 
  104 | export default RegisterPage;
  105 | 
```