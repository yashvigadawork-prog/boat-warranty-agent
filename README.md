# boAt warranty replacement voice agent

A Bolna voice agent for boAt support. The caller gets a verified warranty check and a free replacement pickup, or a ticket and a callback. English and Hindi.

Flow: caller > speech to text > AI model > text to speech, with six tools calling a mock D2C API.

Start here: [one-pager/ONE_PAGER.md](one-pager/ONE_PAGER.md)

- one-pager/prompt_english_v8.md: the prompt (English)
- one-pager/prompt_hindi_lines.md: the Hindi spoken lines
- one-pager/tools/: tool JSON (the class API key is replaced with CLASS_KEY_REMOVED)
- one-pager/test_log/: eval set and test log (real results only)
- deck/pitch_deck_content.md: pitch deck content with sources
