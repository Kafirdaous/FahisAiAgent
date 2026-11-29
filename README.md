# FAHIS AI — Capstone prototype
Windows / VS Code: open this folder, then Terminal > New Terminal.
Run `python -m pip install -r requirements.txt` then `python -m streamlit run app.py`.
Open http://localhost:8501. Demo mode works without a key, using keyword-based FAQ responses (not an LLM).
For staff dashboard and real AI, copy `.env.example` to `.env`, set STAFF_PASSWORD to a private test password, and optionally set OPENAI_API_KEY to your API key. Restart Streamlit. API usage is billed separately. Use synthetic questions/screenshots only; with AI enabled messages and attached screenshots are sent to the AI provider. Local SQLite stores text and tickets without encryption; do not deploy publicly or use real customer data. No connection to FAHIS internal systems. Screenshots are not saved to SQLite. Chat history persists in the current session, not across browser sessions. Tickets are local only. Staff dashboard allows updating status, not replying to customers. Colors approximate, not official brand specifications.

## Manual tests
1. English: Inspection prices — expect published ranges and source.
2. Arabic: أسعار الفحص — expect Arabic answer.
3. Ask about payment or report delivery — expect source and no private data.
4. Ask 'Help' — expect clarification in demo mode.
5. Upload a synthetic PNG showing a website error and ask for help — demo acknowledges upload; API mode analyzes it.
6. Request human agent — expect local ticket ID. Navigate to Support to see ticket.
7. Enter staff password in Staff dashboard, open ticket and update status. Return to Support to verify.
8. Send multiple messages, navigate away and back — expect conversation history. New conversation clears visible chat.
9. Ask for live order status or a private report — no live access; human support is needed.
10. Set an invalid API key and send a question — expect friendly connection error.

Source URLs: https://www.fahis.sa/FAQ ; https://www.fahis.sa/prices ; https://www.fahis.sa/ ; https://www.fahis.sa/ContactUs
Validation: Python syntax and knowledge JSON checked. Full runtime and live API tests require dependencies and credentials; not executed in the build environment.
