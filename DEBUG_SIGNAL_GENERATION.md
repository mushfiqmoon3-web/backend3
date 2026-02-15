# Signal Generation Debugging Guide

## সমস্যা: এক ঘণ্টা পরেও signal generate হচ্ছে না

### ✅ Check করা হয়েছে:

1. **Strategy Configuration:**
   - Strategy ID: `9c5ef018-decf-4ef1-b3cb-ac0b795c1b2a`
   - User ID: `e70b4418-6af6-4930-8e3a-6e772836c44e`
   - Environment: `mainnet`
   - Product: `spot`
   - Exchange: `binance`
   - `is_active`: ✅ true
   - `auto_signal_enabled`: ✅ true
   - `signal_mode`: `auto`
   - `auto_signal_interval`: 1 minute
   - `last_signal_at`: `2026-02-05T22:38:11.186Z` (পুরানো, interval pass করেছে)

2. **Bot Status:**
   - `is_running`: ✅ true (mainnet environment)
   - User ID matches: ✅

3. **API Keys:**
   - ✅ Found: Binance spot mainnet API key
   - `is_active`: ✅ true

4. **Gas Fee Balance:**
   - ✅ Balance: 20 USDT (sufficient)

### 🔍 সম্ভাব্য সমস্যা:

#### 1. **Cron Job চালু আছে কিনা**
```bash
# Backend logs check করুন
# Railway/VPS-এ backend running আছে কিনা দেখুন
```

#### 2. **Backend Server Running**
- Backend server চালু আছে কিনা verify করুন
- Health check: `GET /api/health`

#### 3. **Environment Variables**
- `CRON_ENABLED` ≠ `false` হতে হবে
- `GEMINI_API_KEY` set করা আছে কিনা

#### 4. **Signal Analysis Issues**
- Market data fetch হচ্ছে কিনা
- Signal confidence threshold (0.8 = 80%) meet করছে কিনা
- Gemini API reject করছে কিনা

#### 5. **Trading Session**
- `session_start` এবং `session_end` check করুন
- যদি set করা থাকে, current time session-এর মধ্যে আছে কিনা

### 🛠️ Debugging Steps:

#### Step 1: Manual Signal Generation Test
```bash
# Backend server-এ POST request করুন
curl -X POST http://localhost:3000/api/auto-signal-generator \
  -H "Content-Type: application/json" \
  -d '{"source": "manual_test"}'
```

#### Step 2: Check Backend Logs
```bash
# Railway/VPS logs দেখুন
# এই messages খুঁজুন:
# - "⏳ Strategy ...: Waiting ..."
# - "❌ ...: Engine confidence ..."
# - "🤖 ...: Gemini decision ..."
# - "Bot is not running for strategy ..."
# - "Insufficient gas balance ..."
```

#### Step 3: Verify Cron Job
```bash
# Backend startup logs-এ দেখুন:
# "[cron] jobs scheduled | auto-signal: ..."
```

#### Step 4: Check Database
- `last_signal_at` timestamp update হচ্ছে কিনা
- `webhook_logs` table-এ recent entries আছে কিনা

### 📋 Quick Fixes:

#### Fix 1: Reset last_signal_at
```javascript
// db.json-এ strategy-এর last_signal_at null করুন
"last_signal_at": null
```

#### Fix 2: Check Gemini API Key
```bash
# .env file-এ verify করুন
GEMINI_API_KEY=your_key_here
```

#### Fix 3: Verify Bot Status
```javascript
// Ensure bot_status.is_running = true
// এবং environment match করছে
```

#### Fix 4: Check Signal Confidence
- `min_confidence` threshold কমিয়ে দেখুন (temporarily)
- Strategy config-এ `min_confidence` check করুন

### 🔧 Code Locations:

1. **Cron Schedule**: `backend/src/cron.ts` (line 35-39)
2. **Signal Generation**: `backend/src/routes/autoSignalGenerator.ts` (line 416+)
3. **Signal Analysis**: `backend/src/lib/signalAnalysis.ts`
4. **Gemini Filter**: `backend/src/routes/autoSignalGenerator.ts` (line 217-282)

### 📝 Expected Log Output:

যদি সব ঠিক থাকে, আপনি এই logs দেখবেন:
```
[cron] /api/auto-signal-generator executed
✅ BTCUSDT: Signal approved for execution - action: buy, price: 65000, confidence: 85.0%
```

যদি signal generate না হয়, এই logs দেখবেন:
```
⏳ Strategy ...: Waiting ...s before next signal
❌ BTCUSDT: Engine confidence 75.0% < threshold 80.0%
🤖 BTCUSDT: Gemini REJECTED - ...
```

