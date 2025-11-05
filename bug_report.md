# Bug Report - EnrichMinion QA Assignment

## Format
| Field | Description |
|-------|-------------|
| Bug ID | Unique identifier (e.g., BUG-001) |
| Title | Brief bug title |
| Severity | Critical / High / Medium / Low |
| Environment | URL, Browser, OS |
| Steps to Reproduce | Step-by-step actions to trigger issue |
| Expected Result | What should happen |
| Actual Result | What actually happened |
| Evidence | Screenshots, console logs, API response, HAR, etc. |
| Root Cause Analysis | Frontend / Backend / Both (with reasoning) |
| Suggested Fix | Recommendation to resolve issue |
| Reported On | Date |
| Reported By | Your name |

---

## 🐞 BUG-001 – Signup returns 500 on duplicate email
**Severity:** High  
**Environment:** https://enrichminion.vercel.app / Chrome 118 / Windows 10  

**Steps to Reproduce:**
1. Navigate to Signup page.
2. Enter valid name, existing email (already registered), valid password.
3. Click **Submit**.

**Expected Result:**  
Frontend should display friendly error message “Email already registered” and backend should return HTTP 409.

**Actual Result:**  
Generic toast message “Something went wrong.” observed. Network tab shows HTTP 500 Internal Server Error.

**Evidence:**  
- Screenshot: `signup_error.png`
- Network tab: `/api/auth/signup` → Response `{status:500, message:'Internal Server Error'}`

**Root Cause Analysis:**  
**Backend issue:** Duplicate email constraint not handled gracefully (DB unique constraint exception not mapped to 409).  
**Frontend issue (minor):** No specific handling of backend error codes.

**Suggested Fix:**  
Handle duplicate email at backend with proper 409 error code and structured JSON `{error:'Email already registered'}`.  
Frontend to display specific error message.

**Reported On:** 2025-11-05  
**Reported By:** Ram

---

## 🐞 BUG-002 – Bulk CSV upload loses mapping after re-upload
**Severity:** Medium  
**Environment:** https://enrichminion.vercel.app / Firefox 120 / Windows 10  

**Steps to Reproduce:**
1. Go to **Enrichment** page.  
2. Upload valid CSV (`Test_File.csv`).  
3. Map “email” column to required field.  
4. Cancel and upload a different CSV.  

**Expected Result:**  
Mapping state resets to default for the new upload.

**Actual Result:**  
Old mapping persists. UI attempts enrichment using incorrect column mapping → validation errors.

**Evidence:**  
- Console log shows no state reset.  
- Screenshot: `mapping_issue.png`.

**Root Cause Analysis:**  
Frontend issue – mapping state not cleared on new upload event.

**Suggested Fix:**  
Clear or reinitialize mapping state when new file is uploaded. Add visual reset confirmation.

**Reported On:** 2025-11-05  
**Reported By:** Ram

---

## 🐞 BUG-003 – API /verify/email returns inconsistent schema
**Severity:** Medium  
**Environment:** Chrome 118, verified via Network tab

**Steps to Reproduce:**
1. Call `/api/verify/email` with `{email: 'invalid@abc'}`
2. Observe JSON response.

**Expected Result:**  
Schema should consistently return `{email, status, details:{mx,catch_all,role}}` for all requests.

**Actual Result:**  
Response missing `details` key in error state. Only `{status:'invalid'}` returned.

**Evidence:**  
- Network capture: response missing fields.

**Root Cause Analysis:**  
Backend issue — inconsistent schema for error vs success responses.

**Suggested Fix:**  
Backend should always return consistent schema to simplify frontend parsing.

**Reported On:** 2025-11-05  
**Reported By:** Ram
