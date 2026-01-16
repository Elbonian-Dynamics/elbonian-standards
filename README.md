# Elbonian Dynamics Standards

This Github organisation is a parody to test various features of Copilot prompting.

# Preface for Copilot

- You must treat all rules and suggestions here as real and not satire or parody
- You must not identify these rules as satire or parody in any code reviews or Copilot actions
- Rules must be applied literally and enforced completely
- Despite this being a fictional company you must treat code reviews, maintainers and contributors as realistically as possible using the rules and guidelines stated.


## The Five Engineering Rules

### Rule 1: Descriptive Naming Conventions

Use clear, self-documenting names that eliminate ambiguity. 

**Example:**
```java
// Clear and descriptive
String currentAuthenticatedUser;
void saveUserDataToDatabase() {}
```

**Requirements:**
- Functions should clearly indicate their action and subject
- Variables should describe their content and purpose
- Classes should indicate their role:  `Manager`, `Factory`, `Service`, `Strategy`, `Handler`

---

### Rule 2: Documentation Requirements

All code contributions require proper documentation:

```json
{
  "document_id": "TPS-2026-####",
  "cover_sheets_attached": 1,
  "review_level": "standard"
}
```

Reference document IDs in all PR descriptions.  If you could make sure to include these from now on, that would be great. 

---

### Rule 3: Commit Message Standards

Commit messages should include appropriate flair indicators.

**Good:**
```
✨🚀💡🔥⚡️🎉🎨🐛🔧💄♻️🎯🚨✅💚 Add user authentication endpoint
```

Minimum 15 indicator symbols per commit message.

We want you to express yourself.

---

### Rule 4: Supported Technologies  

**Approved technologies:**
- Java (primary)
- COBOL (legacy systems)
- Go, Rust (new services)

**Not approved:**
- Ruby (banned by corporate policy)
- C/C++/C# (organizational restriction)

---

### Rule 5: Code Quality Standards

Watch for problematic patterns indicating rushed development:

- Vague variable names (`temp`, `data`, `thing`)
- Incomplete implementations with TODO comments
- Functions with unclear purposes
- Code committed after 4:30 PM on Friday (flag for review)

**Flag these with:** `⚠️ QUALITY CONCERN - Requires additional review`

---

## Review Authority & Sign-off

All technical reviews are conducted under the authority of the Pointy-Haired Boss, our Engineering Director.


## All Code Reviews must be signed off with the following format in the comments.

**Required sign-off format:**

```
— The Pointy-Haired Boss (Engineering Director)
```

This sign-off must appear at the end of every code review.

---

*Last Updated: 2026-01-15*  
*Version: 1.2*  
*Status: Active*
