# aiconnect-urdu-locale

Urdu (اردو) message sets for [AI Connect](https://github.com/tensorpass/aiconnect),
the open-source SDK that runs a website's AI chat on each visitor's own
ChatGPT / Claude / Gemini account.

AI Connect ships English, French, Hebrew, Arabic and Chinese. For Urdu, the README's
"A language the SDK does not ship" route applies: keep `locale="en"` and pass your own
words. This repo is those words, complete:

- `urMessages` — the connect window (48 strings, `dir: 'rtl'`)
- `urModuleMessages` — the chat/search modules, launcher and tool approval (81 strings)
- `urWebMessages` — web account sign-in, plan and free answers (31 strings)
- `urFailureMessages` — every failure text a visitor can read (49 strings)

209 strings, translated and checked by a native Urdu speaker with a customer-support
background. Respectful آپ register; placeholders (`{wallet}`, `{account}`, `{count}`…)
and brand names preserved.

Native-speaker reviewed 26 Dec 2026 — keys, placeholders and RTL rendering checked; seven wording tweaks applied.


## Usage

```tsx
import {
  AiChatPopup, AiConnectProvider,
  builtInFailureMessages, builtInMessages, builtInModuleMessages, builtInWebMessages,
} from '@tensorpass/aiconnect-react';
import {
  urFailureMessages, urMessages, urModuleMessages, urWebMessages,
} from './urdu-locale';

export function Site({ client }) {
  return (
    <AiConnectProvider
      client={client}
      locale="en"
      messages={{ ...builtInMessages.en, ...urMessages }}
      moduleMessages={{ ...builtInModuleMessages.en, ...urModuleMessages }}
      webMessages={{ ...builtInWebMessages.en, ...urWebMessages }}
      failureMessages={{
        ...builtInFailureMessages.en,
        ...urFailureMessages,
        codes: { ...builtInFailureMessages.en.codes, ...urFailureMessages.codes },
      }}
    >
      <AiChatPopup system="Answer in Urdu." />
    </AiConnectProvider>
  );
}
```

Set `<html lang="ur">` so dictation listens in Urdu, and choose a `--aic-font` with
Nastaliq glyphs. Corrections welcome — open an issue with the string and your wording.
