# Sending SMS via D-Link DWR-932 Web Interface

This page describes the step-by-step communication and protocol required to send an SMS through the D-Link DWR-932 router’s web interface.

<img width="1024" height="1536" alt="sending sms via dlink dwr-932 web interface" src="https://github.com/user-attachments/assets/2d920bc2-c025-497f-80b7-8196c82fa801" />

---

## **1. Session Initialization**

**Request:**
```
GET http://<router-ip>/index.html
Headers:
  User-Agent: Mozilla/5.0
```

**Response:**
- Usually returns HTML login page.
- May set initial cookies, but not mandatory for login.

---

## **2. Login**

**Request:**
```
POST http://<router-ip>/login.cgi
Headers:
  Content-Type: application/x-www-form-urlencoded; charset=UTF-8
  Origin: http://<router-ip>
  Referer: http://<router-ip>/index.html
  User-Agent: Mozilla/5.0
Body (form-encoded):
  uname=<username>&passwd=<md5(password)>
```

**Response:**
- Must include `Set-Cookie` headers with:
  - `qSessId=<session_id>`
  - `DWRLOGGEDID=<session_id>`

These cookies **must** be included in all subsequent requests.

---

## **3. Retrieve Authorization ID (authID)**

**Request:**
```
GET http://<router-ip>/data.ria?token=1
Headers:
  Referer: http://<router-ip>/controlPanel.html
Cookies:
  qSessId=<session_id>
  DWRLOGGEDID=<session_id>
```

**Response:**
- Returns a plain-text `authID`.
- This `authID` is required for the SMS POST request.

---

## **4. Send SMS**

**Request:**
```
POST http://<router-ip>/webpost.cgi
Headers:
  Content-Type: application/x-www-form-urlencoded; charset=UTF-8
  Origin: http://<router-ip>
  Referer: http://<router-ip>/controlPanel.html
  X-Csrf-Token: <random_6_digit_number>
Cookies:
  qSessId=<session_id>
  DWRLOGGEDID=<session_id>
Body (JSON):
{
  "CfgType": "sms_action",
  "type": "sms_send",
  "msg": "<SMS message in UTF-8>",
  "phone_list": "<recipient_number>",
  "authID": "<authID>"
}
```

**Response (example success):**
```json
{
  "cmd_status": "Done",
  "msgSuccess": "1",
  "msgFail": "0",
  "other_info": { ... }
}
```

**Notes:**
- `X-Csrf-Token` must be a random 6-digit number for each request.
- `msg` must be UTF-8 encoded.
- `phone_list` can contain multiple numbers separated by commas.

---

## **5. Logout**

**Request:**
```
POST http://<router-ip>/login.cgi
Headers:
  Content-Type: application/x-www-form-urlencoded; charset=UTF-8
  Origin: http://<router-ip>
  Referer: http://<router-ip>/controlPanel.html
Cookies:
  qSessId=<session_id>
  DWRLOGGEDID=<session_id>
Body (JSON):
{"logout":"<session_id>"}
```

**Response:**
- Confirms the session has ended.
- No further requests can be made using the same session cookies.

---

## **Sequence Overview**

1. **Initialize session** → `GET /index.html` → retrieve initial cookies.
2. **Login** → `POST /login.cgi` → receive session cookies (`qSessId` and `DWRLOGGEDID`).
3. **Get authID** → `GET /data.ria?token=1` → extract `authID`.
4. **Send SMS** → `POST /webpost.cgi` with `X-Csrf-Token`, cookies, and JSON payload.
5. **Logout** → `POST /login.cgi` with JSON logout body and cookies.

