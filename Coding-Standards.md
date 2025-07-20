# 🧾 Written by: **Montasir Mahmud Saykat**


---

### ✅ **Banking Management System Coding Standards Summary**

**Languages:** HTML, CSS, PHP, JavaScript
**Standards:** Airbnb (HTML, CSS, JS), PSR-1 & PSR-12 (PHP)

---

## 🖼️ HTML (Airbnb Style Guide)

**Rules & Examples:**

* ✅ **Use BEM Naming Convention**
  🔹 `Block__Element--Modifier`
  🔹 Example:

  ```html
  <div class="card__header--highlighted">Account Info</div>
  ```

* ✅ **Use semantic HTML elements**
  🔹 Example:

  ```html
  <header class="navbar">
    <nav class="navbar__menu">
      <a class="navbar__item--active" href="#">Home</a>
    </nav>
  </header>
  ```

* ✅ **Avoid inline styles**
  🔹 ❌ Bad:

  ```html
  <div style="color: red;">Error</div>
  ```

  🔹 ✅ Good:

  ```html
  <div class="error-message">Error</div>
  ```

* ✅ **Indentation:** 2 spaces

---

## 🎨 CSS (Airbnb Style Guide)

**Rules & Examples:**

* ✅ **Use BEM Naming**

  ```css
  .card__title--primary {
    font-weight: bold;
    color: #333;
  }
  ```

* ✅ **Alphabetize and group properties**

  ```css
  .navbar__item--active {
    background-color: #007bff;
    border-radius: 5px;
    color: white;
    font-weight: bold;
    padding: 10px;
  }
  ```

* ✅ **Use external CSS files, not inline styles**

* ✅ **Indentation:** 2 spaces

---

## ⚙️ JavaScript (Airbnb Style Guide)

**Rules & Examples:**

* ✅ **Use `use strict` mode**

  ```javascript
  'use strict';
  ```

* ✅ **Use `const` and `let`, not `var`**

  ```javascript
  const interestRate = 0.05;
  let accountBalance = 10000;
  ```

* ✅ **Use arrow functions**

  ```javascript
  const calculateBalance = (amount, fee) => amount - fee;
  ```

* ✅ **Use descriptive variable and function names**

  ```javascript
  const getAccountSummary = (userId) => { /* ... */ };
  ```

* ✅ **Always use semicolons**

  ```javascript
  let name = "User";
  console.log(name);
  ```

* ✅ **Indentation:** 2 spaces

---

## 🐘 PHP (PSR-1 & PSR-12)

**Rules & Examples:**

* ✅ **Class names in StudlyCaps**

  ```php
  class AccountManager {}
  ```

* ✅ **Function names in camelCase**

  ```php
  public function getUserInfo() {}
  ```

* ✅ **Constants in UPPER\_CASE**

  ```php
  const BANK_NAME = 'Secure Bank';
  ```

* ✅ **Use namespaces and autoloading**

  ```php
  namespace App\Controllers;
  ```

* ✅ **4-space indentation**

  ```php
  public function calculateInterest($amount) {
      return $amount * 0.05;
  }
  ```

* ✅ **No closing `?>` in pure PHP files**

  ```php
  <?php
  // No closing tag here
  ```

* ✅ **Use PHPDoc for documentation**

  ```php
  /**
   * Get account balance by ID
   *
   * @param int $accountId
   * @return float
   */
  public function getBalance(int $accountId): float {
      return 1000.00;
  }
  ```

---


