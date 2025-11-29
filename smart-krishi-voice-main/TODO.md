# TODO: Fix AI Assistant with Google Gemini API and Add Real-Time Voice Functionality

## Tasks
- [x] Update Supabase chat-ai function to use Google Gemini API with provided key
- [x] Implement voice input using Web Speech API in FarmerChat component
- [x] Implement voice output using Speech Synthesis API in FarmerChat component
- [x] Add error handling for unsupported browsers and API failures
- [ ] Test voice functionality and AI responses

## Notes
- Google API key: AIzaSyAjJBdkFZGF--NRB7iBcLXWiSQGue_okZ0
- Set GOOGLE_API_KEY as environment variable in Supabase Edge Functions
- Voice features use browser APIs, fallback to text if unsupported
