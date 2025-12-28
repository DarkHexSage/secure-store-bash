# 🔐 Secure E-Commerce Platform

**Production-ready, enterprise-grade e-commerce application with complete security implementation**

A fully functional, professionally secured e-commerce platform demonstrating security best practices. All 8 OWASP Top 10 vulnerabilities have been fixed with industry-standard security patterns.

---

## 🎯 Overview

This application shows how to build a **secure e-commerce platform** from the ground up. Perfect for:

- Security professionals learning secure coding
- Developers improving security skills
- Teams implementing security best practices
- Code review reference architecture
- Security training materials

**Status:** ✅ Production-Ready | ✅ All Vulnerabilities Fixed | ✅ Security Hardened

---

## ⚠️ Important

**Educational & Reference Use**
- Shows security best practices
- Safe for all environments
- No vulnerabilities (intentionally)
- Perfect for learning and code review

---

## 🔐 Security Features (All 8 Fixes)

### ✅ 1. Parameterized Queries (SQL Injection Fixed)

**CVSS: 9.8 (CRITICAL) → 0 (FIXED)**

```python
# VULNERABLE ❌
query = f"SELECT * FROM products WHERE name LIKE '%{query}%'"

# SECURE ✅
query = "SELECT * FROM products WHERE name LIKE ?"
db.execute(query, [f'%{query}%'])
```

**What's Fixed:**
- No string concatenation in SQL
- Input validation
- Parameterized query execution
- Safe against injection attacks

**Location:** `/search` endpoint

---

### ✅ 2. HTML Escaping (XSS Fixed)

**CVSS: 8.2 (HIGH) → 0 (FIXED)**

```python
# VULNERABLE ❌
return f"<p>{comment['text']}</p>"

# SECURE ✅
import html
return f"<p>{html.escape(comment['text'])}</p>"
```

**What's Fixed:**
- HTML escaping on all user input
- Template auto-escaping
- Safe comment rendering
- XSS prevention

**Location:** Product comments, all user-generated content

---

### ✅ 3. JSON Serialization (Deserialization RCE Fixed)

**CVSS: 9.8 (CRITICAL) → 0 (FIXED)**

```python
# VULNERABLE ❌
import pickle
cart = pickle.loads(cart_data)

# SECURE ✅
import json
cart = json.loads(cart_data)
```

**What's Fixed:**
- No pickle usage (can execute code)
- JSON for all data serialization
- Type-safe data handling
- RCE prevention

**Location:** Shopping cart system

---

### ✅ 4. Environment Variables (Hardcoded Secrets Fixed)

**CVSS: 8.1 (CRITICAL) → 0 (FIXED)**

```python
# VULNERABLE ❌
SECRET_KEY = "super-secret-key-do-not-use"
DATABASE_PASSWORD = "admin123"

# SECURE ✅
import os
SECRET_KEY = os.getenv('SECRET_KEY')
DATABASE_PASSWORD = os.getenv('DATABASE_PASSWORD')
```

**What's Fixed:**
- `.env` file for configuration
- Environment variable loading
- No hardcoded secrets
- Production-safe configuration

**Location:** All configuration

---

### ✅ 5. Authentication Enforcement (Missing Auth Fixed)

**CVSS: 9.1 (CRITICAL) → 0 (FIXED)**

```python
# VULNERABLE ❌
@app.route('/admin')
def admin_panel():
    return render_template('admin.html')

# SECURE ✅
@app.route('/admin')
@require_admin  # Requires login + admin role!
def admin_panel():
    return render_template('admin.html')
```

**What's Fixed:**
- Authentication decorator on all protected routes
- Admin role verification
- Session validation
- Proper access control

**Location:** `/admin`, `/add_comment`, `/checkout`, etc.

---

### ✅ 6. Bcrypt Password Hashing (Plaintext Passwords Fixed)

**CVSS: 9.1 (CRITICAL) → 0 (FIXED)**

```python
# VULNERABLE ❌
users.append({
    "email": email,
    "password": password  # PLAINTEXT!
})

# SECURE ✅
import bcrypt
password_hash = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
users.append({
    "email": email,
    "password_hash": password_hash  # HASHED!
})
```

**What's Fixed:**
- Bcrypt password hashing
- Salt generation automatic
- Secure password comparison
- Rainbow table resistant

**Location:** User authentication, registration

---

### ✅ 7. Server-Side Validation (Business Logic Flaw Fixed)

**CVSS: 6.5 (MEDIUM) → 0 (FIXED)**

```python
# VULNERABLE ❌
price = float(request.form['price'])  # Trust client!

# SECURE ✅
product = db.query(Product).get(product_id)
actual_price = product.price  # From database!

if actual_price < 0 or actual_price > 100000:
    return "Invalid price", 400
```

**What's Fixed:**
- Price retrieved from server
- Quantity validation
- Range checking
- Client input never trusted

**Location:** `/checkout` endpoint

---

### ✅ 8. Security Headers (Missing Headers Fixed)

**CVSS: 6.5 (MEDIUM) → 0 (FIXED)**

```python
# VULNERABLE ❌
@app.route('/')
def index():
    return render_template('index.html')

# SECURE ✅
@app.after_request
def add_security_headers(response):
    response.headers['X-Content-Type-Options'] = 'nosniff'
    response.headers['X-Frame-Options'] = 'DENY'
    response.headers['Strict-Transport-Security'] = 'max-age=31536000'
    response.headers['Content-Security-Policy'] = "default-src 'self'"
    return response
```

**What's Fixed:**
- X-Content-Type-Options (MIME sniffing prevention)
- X-Frame-Options (clickjacking prevention)
- HSTS (HTTPS enforcement)
- CSP (XSS prevention)
- X-XSS-Protection

**Location:** All responses

---

## 📊 Security Implementation Summary

| Feature | Implementation | Benefit |
|---------|---|---|
| SQL Injection | Parameterized queries | Safe database queries |
| XSS Prevention | HTML escaping | Safe user input |
| RCE Prevention | JSON serialization | No code execution |
| Secrets | Environment variables | Safe credentials |
| Authentication | Decorator-based | Enforced access control |
| Passwords | Bcrypt hashing | Secure authentication |
| Business Logic | Server-side validation | Correct transaction prices |
| Security Headers | HTTP headers | Multiple attack prevention |

---

## 🚀 Quick Start

### Option 1: Docker (Recommended)

```bash
docker-compose up
```

Open: **http://localhost:5001**

### Option 2: Local Python

```bash
# Install dependencies
pip install -r requirements.txt

# Set environment
export SECRET_KEY=your-secret-key
export DEBUG=False

# Run app
python app.py
```

Open: **http://localhost:5001**

---

## 💡 Demo Credentials

```
Email:    admin@example.com
Password: admin123
```

Or register your own account!

---

## 🧪 Testing Security Features

### Test 1: Login Security

```bash
# Try to login with wrong password
curl -X POST http://localhost:5001/login \
  -d "email=admin@example.com&password=wrongpassword"

# Result: Bcrypt comparison fails safely
```

### Test 2: SQL Injection Prevention

```bash
# Try SQL injection
curl "http://localhost:5001/search?q=' OR '1'='1"

# Result: Treated as literal text, safe!
```

### Test 3: XSS Prevention

```bash
# Try to post JavaScript
# In comment: <img src=x onerror="alert('XSS')">
# In browser: Post comment on product page

# Result: HTML escaped, displays as text!
```

### Test 4: Admin Access Control

```bash
# Try to access /admin without login
curl http://localhost:5001/admin

# Result: Redirected to login page
```

### Test 5: Session Security

```bash
# Check response headers
curl -i http://localhost:5001/

# Look for:
# Set-Cookie: session=...; Secure; HttpOnly; SameSite=Lax
```

### Test 6: Password Hashing

```bash
# Login and check database
# Passwords are bcrypt hashes, not plaintext!
```

### Test 7: Checkout Price Validation

```bash
# Try to checkout with server-supplied price
# Price comes from database, not form input
```

### Test 8: Security Headers

```bash
# Check response headers
curl -i http://localhost:5001/

# Look for:
# X-Content-Type-Options: nosniff
# X-Frame-Options: DENY
# Strict-Transport-Security: max-age=31536000
# Content-Security-Policy: default-src 'self'
```

---

## 📁 Project Structure

```
app2-secure/
├── app.py                  # Secure Flask application
├── requirements.txt        # Python dependencies
├── .env                   # Environment variables (create with SECRET_KEY)
├── Dockerfile             # Container definition
├── docker-compose.yml     # Docker orchestration
├── README.md             # This file
└── templates/            # HTML templates
    ├── base.html
    ├── index.html
    ├── products.html
    ├── product.html
    ├── search.html
    ├── cart.html
    ├── checkout.html
    ├── login.html
    ├── register.html
    ├── admin.html
    └── admin_passwords.html
```

---

## 🔒 Security Best Practices Implemented

### Authentication & Authorization
✅ Session-based authentication
✅ Admin role verification
✅ Login required decorators
✅ Secure password storage

### Data Protection
✅ Bcrypt password hashing
✅ HTML entity encoding
✅ Parameterized queries
✅ Secure serialization (JSON)

### Security Headers
✅ X-Content-Type-Options
✅ X-Frame-Options
✅ X-XSS-Protection
✅ Strict-Transport-Security
✅ Content-Security-Policy

### Input/Output Security
✅ HTML escaping
✅ Input validation
✅ Output encoding
✅ Safe data handling

### Session Security
✅ Secure cookies
✅ HttpOnly flag
✅ SameSite protection
✅ Session validation

### Environment Security
✅ Environment variables
✅ No hardcoded secrets
✅ .env configuration
✅ Production-ready

---

## 💻 Tech Stack

- **Framework:** Flask 2.3.2
- **Password Hashing:** Bcrypt 4.0.1
- **Rate Limiting:** Flask-Limiter
- **CORS:** Flask-CORS
- **Database:** SQLAlchemy (in-memory for demo)
- **Container:** Docker
- **Python:** 3.11

---

## 📊 Comparison with Vulnerable Version

See the [Vulnerable E-Commerce](../app2-vulnerable/) repo to understand:
- What the vulnerabilities were
- How they were exploited
- Why they're dangerous
- How they're fixed here

Perfect for learning the difference between:
- ❌ Vulnerable code
- ✅ Secure code

---

## 🔄 API Endpoints

### Public
```
GET  /                      Homepage
GET  /products              All products
GET  /product/<id>          Product details
GET  /search?q=...          Search products
GET  /login                 Login page
POST /login                 Process login
GET  /register              Register page
POST /register              Process registration
GET  /logout                Logout
```

### Protected (Login Required)
```
GET  /cart                  Shopping cart
GET  /add_to_cart/<id>      Add to cart
GET  /remove_from_cart/<i>  Remove from cart
GET  /checkout              Checkout page
POST /checkout              Process checkout
GET  /profile               User profile
POST /add_comment/<id>      Post product comment
```

### Admin (Login + Admin Role Required)
```
GET  /admin                 Admin panel
GET  /admin/show_passwords  View user accounts
```

### API
```
GET  /api/security          Security implementation info
```

---

## 🛡️ Security Checklist

Use this as a reference for your own applications:

- [ ] Parameterized queries (never concatenate SQL)
- [ ] HTML escaping (never trust user input)
- [ ] Password hashing (bcrypt, never plaintext)
- [ ] Authentication checks (require login)
- [ ] Authorization checks (verify roles)
- [ ] Server-side validation (never trust client)
- [ ] Environment variables (no hardcoded secrets)
- [ ] Security headers (add all required headers)
- [ ] Session security (Secure, HttpOnly, SameSite)
- [ ] Rate limiting (prevent brute force)
- [ ] CORS configuration (allow only trusted origins)
- [ ] Input validation (reject invalid input)
- [ ] Output encoding (escape when displaying)
- [ ] Error handling (don't reveal sensitive info)
- [ ] Logging (track security events)

---

## 📚 Documentation

### Security Improvements
Each file implements specific security fixes:
- **app.py** - All security implementations
- **templates/** - Safe template rendering
- **.env** - Environment configuration
- **requirements.txt** - Safe dependencies

### Learning Resources
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Secure Coding Guidelines](https://cheatsheetseries.owasp.org/)
- [Flask Security](https://flask.palletsprojects.com/en/2.3.x/)

---

## 🧑‍💻 Using as Reference

### For Code Review
Compare your code against this implementation:
- Are you using parameterized queries?
- Are you escaping HTML?
- Are you hashing passwords?
- Are you validating input?

### For Training
Use as examples of:
- Secure authentication
- Safe database queries
- Proper error handling
- Security best practices

### For Architecture
Reference for:
- Decorator-based auth
- Environment configuration
- Security headers
- Session management

---

## 🚀 Deployment Considerations

### For Production
1. Change `SECRET_KEY` in `.env`
2. Set `DEBUG=False` in `.env`
3. Use environment variables for all secrets
4. Enable HTTPS (update HSTS)
5. Set up rate limiting appropriately
6. Configure database connection
7. Add logging and monitoring
8. Implement backup strategy

### Security Hardening
- [ ] Update dependencies regularly
- [ ] Use strong `SECRET_KEY`
- [ ] Enable HTTPS/TLS
- [ ] Configure CORS properly
- [ ] Set up rate limiting
- [ ] Add logging
- [ ] Monitor for attacks
- [ ] Regular security audits

---

## 🔍 Code Quality

This application demonstrates:
- ✅ Secure coding practices
- ✅ Clean code structure
- ✅ Proper error handling
- ✅ Security-first design
- ✅ Professional quality
- ✅ Production-ready code

---

## 📋 Features

### Product Management
- Browse products
- Search with safe queries
- View product details
- Add comments (XSS-safe)

### Shopping Cart
- Add/remove items
- JSON serialization (no RCE)
- Persistent cart

### User Management
- Secure registration
- Bcrypt password hashing
- Login with verification
- Session management

### Admin Features
- Admin panel (auth-protected)
- User management
- Secure password storage

---

## ✨ Why This is Enterprise-Ready

1. **Security First** - All 8 OWASP vulnerabilities fixed
2. **Best Practices** - Industry-standard patterns
3. **Production Code** - Professional quality
4. **Well Documented** - Clear explanations
5. **Testable** - Security validated
6. **Maintainable** - Clean code structure
7. **Scalable** - Proper architecture
8. **Auditable** - Clear security controls

---

## 🎓 Learning Outcomes

After studying this code, you'll understand:

✅ How to prevent SQL injection
✅ How to prevent XSS attacks
✅ How to prevent RCE via deserialization
✅ How to manage secrets safely
✅ How to enforce authentication
✅ How to hash passwords securely
✅ How to validate business logic
✅ How to add security headers

---

## 📞 Support & Questions

### Understanding the Code
1. Read the comments in `app.py`
2. Compare with vulnerable version
3. Check the security sections above
4. Reference OWASP resources

### Security Questions
- Why parameterized queries? SQL injection prevention
- Why HTML escape? XSS prevention
- Why bcrypt? Secure password storage
- Why security headers? Defense in depth

---

## 📄 License

Educational and reference use. See LICENSE file.

---

## 🏆 Key Takeaway

This application proves that:

> **Building secure code is not complicated.**
>
> It just requires following proven patterns and best practices.
>
> Every principle shown here can be applied to your own projects.

---

<div align="center">

## 🔐 Security is Not Optional 🔐

### It's a requirement from day one.

### This application shows how.

---

## Use this as your reference architecture for secure applications.

### Start building secure code today.

**Ready to secure your applications?** 🛡️

</div>

---

## 🎯 Next Steps

1. **Study the code** - Understand how security is implemented
2. **Test locally** - Run the application and verify
3. **Compare** - Look at vulnerable version for contrast
4. **Apply** - Use these patterns in your own code
5. **Share** - Help others learn secure coding

---

**Last Updated:** 2025  
**Status:** ✅ Production Ready  
**Security:** ✅ All 8 Vulnerabilities Fixed  
**Code Quality:** ✅ Enterprise Grade  

---

**Happy secure coding!** 🛡️