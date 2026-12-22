# Text draft card

A card for text drafts that knows who each one is for. Use it when both are true:
- the app can show an HTML widget in the chat, with a `sendPrompt` function
- a connected tool can open a text draft or send a text

Otherwise use the app's own message card, labeled with who it is for. Emails always use the app's own card.

## How to use it

1. If the widget tool asks for its guide to be read first, read it once. Do not mention it.
2. Show **one** widget with all the text drafts in it. Copy the code below and change only the two lines marked CHANGE:
   - `drafts`: one entry for each, most urgent first. `label` is a few words on what it is, then who it is for, such as "Warm send-off to Ana". `number` is the full number with +1. For a group, use an empty `number`, and only Copy will show.
   - `can`: "open" only if a tool can open a draft on this Mac, and "send" only if a tool can send. On a phone, leave out "open".
3. Write each text as a JSON string. Use `\n` for a new line, and write any `</` as `<\/`.
4. Do not repeat the drafts below the card, and do not add the "open it" or "send it" line.

## When a button is clicked

It arrives as a message from the agent with the person, the number, and the exact words, which they may have edited.
- "Open this in Messages to...": open it with those words. Reply in one short line.
- "Send this text to...": this is the yes for that text, to that number. Send it exactly as written, and report what the tool says.
- If the number is not one from the drafts shown, stop and ask.

## Code

```html
<h2 class="sr-only">Text drafts that can be edited, opened in Messages, sent, or copied.</h2>
<div id="cards"></div>
<script>
var drafts = [{"label":"Warm send-off to Ana","to":"Ana Lee","number":"+17145550100","text":"Hi Ana!"}]; // CHANGE
var can = ["open", "send"]; // CHANGE
function el(tag, css, text) { var e = document.createElement(tag); if (css) e.style.cssText = css; if (text) e.textContent = text; return e; }
drafts.forEach(function (d, i) {
  var card = el('div', 'background:var(--surface-2);border:0.5px solid var(--border);border-radius:12px;padding:1rem 1.25rem;margin:0 0 12px');
  var head = el('div', 'display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;font-size:14px;margin-bottom:10px');
  head.append(el('span', 'font-weight:500', d.label), el('span', 'color:var(--text-secondary)', d.number.replace(/^\+1(\d{3})(\d{3})(\d{4})$/, '($1) $2-$3') || 'Group'));
  var tag = el('label', '', 'Message to ' + d.to); tag.className = 'sr-only'; tag.htmlFor = 'draft' + i;
  var box = el('textarea', 'width:100%;box-sizing:border-box;font-size:15px;line-height:1.6;resize:vertical');
  box.id = 'draft' + i; box.value = d.text;
  var row = el('div', 'display:flex;gap:8px;flex-wrap:wrap;margin-top:10px');
  var note = el('div', 'font-size:13px;color:var(--text-secondary);margin-top:8px'); note.setAttribute('aria-live', 'polite');
  function button(icon, words, act) {
    var b = el('button'), ic = el('i'); ic.className = 'ti ' + icon; ic.setAttribute('aria-hidden', 'true');
    b.append(ic, ' ' + words);
    b.onclick = function () { var t = box.value.trim(); if (!t) { note.textContent = 'Write a message first'; box.focus(); return; } act(t, b); };
    row.append(b);
  }
  var who = d.to + ' at ' + d.number + ', exactly as written:\n\n';
  if (d.number && can.indexOf('open') > -1) button('ti-message', 'Open in Messages ↗', function (t) { note.textContent = 'Opening in Messages'; sendPrompt('Open this in Messages to ' + who + t); });
  if (d.number && can.indexOf('send') > -1) button('ti-send', 'Send ↗', function (t, b) { if (b.dataset.sent === t) { note.textContent = 'Already asked. See the chat below'; return; } b.dataset.sent = t; note.textContent = 'Asked Claude to send this'; sendPrompt('Send this text to ' + who + t); });
  button('ti-copy', 'Copy', function (t) {
    box.select();
    var no = function () { note.textContent = 'Selected. Press Command C to copy'; };
    if (navigator.clipboard) navigator.clipboard.writeText(t).then(function () { note.textContent = 'Copied'; }, no); else no();
  });
  box.oninput = function () { note.textContent = ''; box.style.height = 'auto'; box.style.height = box.scrollHeight + 4 + 'px'; };
  card.append(head, tag, box, row, note);
  document.getElementById('cards').append(card);
  box.style.height = Math.max(box.scrollHeight + 4, 72) + 'px';
});
</script>
```
