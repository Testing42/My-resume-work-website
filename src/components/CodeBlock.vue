<template>
  <div class="ide">
    <div class="ide-bar">
      <div class="flex items-center gap-2 min-w-0">
        <span class="ide-dot bg-[#ff5f57]"></span>
        <span class="ide-dot bg-[#febc2e]"></span>
        <span class="ide-dot bg-[#28c840]"></span>
        <span class="ml-2 truncate text-xs text-slate-400 font-mono">{{ file }}</span>
        <span v-if="langLabel" class="ide-lang">{{ langLabel }}</span>
      </div>
      <button
        class="shrink-0 text-xs px-3 py-1.5 rounded-lg border border-white/15 text-slate-300 hover:border-brand hover:text-brand-light transition-colors"
        @click="copy"
      >
        {{ copied ? 'Copied!' : 'Copy' }}
      </button>
    </div>

    <div class="overflow-x-auto">
      <table class="ide-code">
        <tbody>
          <tr v-for="(line, li) in lines" :key="li">
            <td class="ide-ln">{{ li + 1 }}</td>
            <td class="ide-src"><span
              v-for="(token, ti) in line"
              :key="ti"
              :class="token.t === 'plain' ? '' : 'tk-' + token.t"
            >{{ token.s }}</span></td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
// ------------------------------------------------------------------
// Tiny language-aware colouriser for the code viewer.
// Each language is an ordered list of token rules. Rules are combined
// into one alternation, so a rule's regex must only use NON-capturing
// groups (?: ...) — the wrapper group is what identifies the token.
// Tokens are rendered as Vue text nodes (never v-html), so nothing in
// a code sample can inject markup.
// ------------------------------------------------------------------
const LANG_RULES = {
  powershell: [
    { t: 'comment', re: /#[^\n]*/ },
    { t: 'string', re: /"(?:[^"`]|`.)*"|'[^']*'/ },
    { t: 'variable', re: /\$[\w{}:]+|@\w+/ },
    { t: 'param', re: /-[A-Za-z][\w-]*/ },
    { t: 'member', re: /\.[A-Za-z]\w*/ },
    { t: 'cmdlet', re: /\b[A-Z][a-z]+(?:-[A-Za-z]\w+)+\b/ },
    { t: 'keyword', re: /\b(?:Where|ForEach|if|elseif|else|foreach|for|while|do|function|param|begin|process|end|switch|try|catch|finally|in|and|or|not)\b/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  bash: [
    { t: 'comment', re: /#[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"|'[^']*'/ },
    { t: 'variable', re: /\$\{?\w+\}?|\$[@*#?!]/ },
    { t: 'keyword', re: /\b(?:if|then|else|elif|fi|for|while|until|do|done|case|esac|function|in|export|local|readonly|return|exit|set|unset|source|read|echo|printf|cd|shift)\b/ },
    { t: 'cmdlet', re: /\b(?:sudo|apt|apt-get|yum|dnf|systemctl|journalctl|grep|awk|sed|curl|wget|tar|gzip|find|xargs|mkdir|cp|mv|rm|chmod|chown|ssh|scp|rsync|git|docker|kubectl)\b/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  python: [
    { t: 'comment', re: /#[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"|'(?:[^'\\]|\\.)*'/ },
    { t: 'keyword', re: /\b(?:def|class|return|if|elif|else|for|while|import|from|as|with|try|except|finally|raise|lambda|pass|break|continue|global|nonlocal|yield|assert|del|async|await|and|or|not|in|is|None|True|False|self)\b/ },
    { t: 'cmdlet', re: /\b(?:print|len|range|str|int|float|list|dict|set|tuple|open|enumerate|zip|sorted|min|max|sum|abs|input|type|isinstance)\b/ },
    { t: 'func', re: /\b[A-Za-z_]\w*(?=\s*\()/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  javascript: [
    { t: 'comment', re: /\/\/[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"|'(?:[^'\\]|\\.)*'|`(?:[^`\\]|\\.)*`/ },
    { t: 'keyword', re: /\b(?:const|let|var|function|return|if|else|for|while|do|switch|case|break|continue|class|extends|super|new|this|import|export|from|default|async|await|try|catch|finally|throw|typeof|instanceof|delete|of|in|null|undefined|true|false)\b/ },
    { t: 'cmdlet', re: /\b(?:console|document|window|Math|JSON|Object|Array|String|Number|Promise|fetch|require|process)\b/ },
    { t: 'member', re: /\.[A-Za-z_$]\w*/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  go: [
    { t: 'comment', re: /\/\/[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"|`[^`]*`/ },
    { t: 'keyword', re: /\b(?:package|import|func|return|if|else|for|range|switch|case|default|type|struct|interface|map|slice|chan|go|defer|select|var|const|break|continue|fallthrough|nil|true|false|string|int|int64|float64|bool|byte|error)\b/ },
    { t: 'cmdlet', re: /\b(?:fmt|log|os|net|http|time|strings|sync|context|errors)\b/ },
    { t: 'member', re: /\.[A-Za-z_]\w*/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],

  csharp: [
    { t: 'comment', re: /\/\/[^\n]*/ },
    { t: 'string', re: /"(?:[^"\\]|\\.)*"|'(?:[^'\\]|\\.)*'/ },
    { t: 'attribute', re: /\[[A-Z]\w*(?:\([^)]*\))?\]/ },
    { t: 'keyword', re: /\b(?:using|namespace|class|record|interface|public|private|protected|internal|static|readonly|const|void|new|return|if|else|for|foreach|while|do|switch|case|break|continue|try|catch|finally|throw|var|async|await|string|int|long|double|bool|true|false|null|in|get|set|this)\b/ },
    { t: 'cmdlet', re: /\b(?:Console|DateTime|Environment|File|Directory|Path|String|List|Dictionary|Task|Math)\b/ },
    { t: 'member', re: /\.[A-Za-z_]\w*/ },
    { t: 'number', re: /\b\d+(?:\.\d+)?\b/ },
  ],
};

const LANG_LABELS = {
  powershell: 'PowerShell',
  bash: 'Bash',
  python: 'Python',
  javascript: 'JavaScript',
  go: 'Go',
  csharp: 'C#',
};

// One compiled alternation per language, built on first use.
const COMPILED = {};

function compiledFor(lang) {
  if (COMPILED[lang]) return COMPILED[lang];
  const rules = LANG_RULES[lang];
  if (!rules) return null;
  COMPILED[lang] = {
    re: new RegExp(rules.map((r) => `(${r.re.source})`).join('|'), 'g'),
    types: rules.map((r) => r.t),
  };
  return COMPILED[lang];
}

function tokenize(code, lang) {
  const compiled = compiledFor(lang);
  if (!compiled) {
    return code.split('\n').map((line) => [{ t: 'plain', s: line }]);
  }

  return code.split('\n').map((line) => {
    const tokens = [];
    let cursor = 0;
    let match;
    compiled.re.lastIndex = 0;
    while ((match = compiled.re.exec(line)) !== null) {
      if (match.index > cursor) tokens.push({ t: 'plain', s: line.slice(cursor, match.index) });
      const type = compiled.types.findIndex((_, group) => match[group + 1] !== undefined);
      tokens.push({ t: type >= 0 ? compiled.types[type] : 'plain', s: match[0] });
      cursor = match.index + match[0].length;
    }
    if (cursor < line.length) tokens.push({ t: 'plain', s: line.slice(cursor) });
    return tokens;
  });
}

export default {
  props: {
    code: { type: String, required: true },
    lang: { type: String, default: 'plain' },
    file: { type: String, default: 'snippet' },
  },
  data() {
    return {
      copied: false,
    };
  },
  computed: {
    lines() {
      return tokenize(this.code, this.lang);
    },
    langLabel() {
      return LANG_LABELS[this.lang] || '';
    },
  },
  methods: {
    async copy() {
      try {
        await navigator.clipboard.writeText(this.code);
        this.copied = true;
        setTimeout(() => (this.copied = false), 2000);
      } catch {
        // Clipboard API unavailable (e.g. insecure context) — ignore
      }
    },
  },
};
</script>

<style scoped>
.ide {
  background: #0b0b10;
  border: 1px solid rgb(255 255 255 / 0.08);
  border-radius: 0.75rem;
  overflow: hidden;
}
.ide-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  padding: 0.5rem 0.75rem;
  background: #15151d;
  border-bottom: 1px solid rgb(255 255 255 / 0.08);
}
.ide-dot {
  width: 0.75rem;
  height: 0.75rem;
  border-radius: 9999px;
  flex-shrink: 0;
}
.ide-lang {
  padding: 0.1rem 0.5rem;
  border-radius: 9999px;
  border: 1px solid rgb(168 85 247 / 0.4);
  background: rgb(168 85 247 / 0.15);
  color: #c084fc;
  font-size: 0.6875rem;
  white-space: nowrap;
}
.ide-code {
  width: 100%;
  border-collapse: collapse;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, 'Liberation Mono', monospace;
  font-size: 0.8125rem;
  line-height: 1.5rem;
}
.ide-ln {
  width: 1%;
  padding: 0 0.75rem;
  text-align: right;
  white-space: nowrap;
  color: #4d4d60;
  background: #0e0e14;
  border-right: 1px solid rgb(255 255 255 / 0.06);
  user-select: none;
}
.ide-src {
  padding: 0 1rem;
  white-space: pre;
  color: #e2e8f0;
}
.ide-code tr:hover .ide-ln {
  color: #c084fc;
}
.ide-code tr:hover .ide-src {
  background: rgb(255 255 255 / 0.035);
}

/* token colours, close to VS Code's dark scheme */
.tk-comment { color: #6a9955; font-style: italic; }
.tk-string { color: #ce9178; }
.tk-variable { color: #9cdcfe; }
.tk-param { color: #9cdcfe; }
.tk-member { color: #4fc1ff; }
.tk-cmdlet { color: #dcdcaa; }
.tk-keyword { color: #569cd6; }
.tk-number { color: #b5cea8; }
.tk-func { color: #dcdcaa; }
.tk-attribute { color: #d7ba7d; }
</style>
