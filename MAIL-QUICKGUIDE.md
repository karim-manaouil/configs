NEOMUTT QUICK GUIDE (lei + notmuch setup)       type `usemutt` to see this
=========================================================================

START / SYNC
  neomutt              open the mail client (starts on `me`)
  mail-sync            fetch new mail now (lei up + notmuch new + tag backup)
  Auto-sync            systemd timer, every 30 min:  systemctl --user status mail-sync.timer
                       logs: journalctl --user -u mail-sync
  lei edit-search ~/Mail/lei/mm                     change a search
  Open views do not refresh by themselves: press $ or re-enter the folder.

VIRTUAL FOLDERS (jump with . + letter; `c` then `?` also lists them)
  .i me   .m mm   .k kvm   .a arm64   .l llm   .o ongoing   .n next   .N notable
  Big folders take 10-40 s to open; reopening a notmuch view is still ~6 s.
  me       threads I am in (To/Cc/From)           [inbox only]  (empty until you have mail)
  mm       linux-mm list                          [inbox only]
  kvm      kvm + kvmarm lists                     [inbox only]
  arm64    linux-arm-kernel list                  [inbox only]
  llm      LLM-picked mail (later)
  ongoing  tagged "ongoing" (any thread I posted in, or tagged with ,o)
  next     tagged "next": do soon
  notable  tagged "notable": interesting, not urgent
  Archived and deleted threads are not in the list views (inbox is removed).

MOVING AROUND
  Index:  Up/Down move message, Ctrl+n/Ctrl+p next/previous thread, Enter open
          Space page down, PgUp/PgDn page, Mouse wheel moves 3 messages
          Threads start collapsed. `-` / za expand-collapse this thread, `=` / zA all (see COLLAPSED THREADS)
          q back/quit    / search, n next match    $ refresh
          l pattern limit the view  (`l all` resets)     see LIMIT PATTERNS
  Pager:  Up/Down, PgUp/PgDn, Space, Mouse wheel scroll the text (3 lines per notch)
          j / k next / previous message     Tab next unread     i back to index
          h full headers     v attachments     Ctrl+r mark thread read

WHEN A REPLY ARRIVES IN A THREAD
  After the next sync the thread turns bold, its (N) count grows and it moves to the top.
  It keeps the thread's tags (ongoing, next, ...). Press $ to refresh the open view.
  Archived thread: reply stays archived (not in the inbox, still unread). Purged thread: only the
  new reply comes back. Your own reply tags the thread ongoing.

DISPLAY
  Newest threads on top. Dates look like `02 Oct 25`; no message number; `(3)` = messages in the thread
  (index_format in neomuttrc).
  Unread messages are bold and bright, read ones dim gray, flagged ones red.

COLLAPSED THREADS (folders open with one line per thread)
  za / Esc-v   expand or collapse the thread under the cursor
  zA / Esc-V   expand or collapse ALL threads (press twice if some were open)
  Collapsed lines show the first message; a thread with unread mail is still collapsed.

THREAD ORDER (switch at runtime, index only)
  ,sf  by FIRST message (the 00/NN cover letter), newest thread on top
  ,sF  by first message, oldest thread on top
  ,sl  by LAST activity (newest reply), newest at the bottom
  ,sL  by last activity, newest on top                          <- startup default
  Order uses the message Date: header, not the download time. By hand: :set sort_aux=...
  then toggle `:set sort=date` and `:set sort=threads` (neomutt does not re-sort on its own).

TAG THE WHOLE THREAD (index and pager; the prefix is a comma)
  ,a   archive      tag "archived", remove inbox+unread. Replies inherit it and stay archived
                    (out of the inbox views, still marked unread). Views ongoing/next/notable still show them.
  ,A   unarchive    back to the inbox
  ,n   +next        ,N   remove next
  ,m   +notable     ,M   remove notable
  ,o   +ongoing     ,O   remove ongoing     (auto-set when you post in a thread)
  ,t   add ANY tag  type the name, e.g. future, then Enter.   ,T  remove any tag
  ,d   delete       tag only (file kept; does NOT hide it in tag views like ongoing). `d` does the same.
  ,X   PURGE        IMMEDIATELY and permanently delete the thread's files from ~/Mail/lei|llm and
                    from notmuch. No prompt, no undo; the thread vanishes in place (cursor stays).
                    Your own sent mail is kept (then press `$` to refresh). Purged IDs are
                    remembered (~/.local/share/mail-purged-ids) so lei cannot bring them back.

REPLYING AND COMPOSING
  r reply to sender    g group reply (normal for kernel lists)    L list reply
  m new message        f forward
  In the editor: vim, tw=72. Quote with ">" and trim.
  y send    q abort/postpone    a attach file    e edit again    t / c edit To / Cc
  Headers are editable. Sent copies go to ~/Mail/sent.
  Etiquette: plain text, no top-posting, trim quotes, inline replies.

LIMIT PATTERNS (type `l`, then pattern; `l all` to reset)
  ~N new      ~U unread     ~F flagged
  ~d<1w newer than 1 week   ~d>1m older than 1 month
  ~f name from   ~s text subject   ~b text body   ~C addr To or Cc   ~= duplicates
  combine:   ~N ~s "PATCH v"   (and)      ~f akpm | ~f torvalds   (or)
  Ex: l ~s guest_memfd        l ~b "contpte" ~d<2w

FETCH ONE THREAD FROM LORE  (e.g. to answer an old message)
  fetchlore FOLDER [+tag|-tag ...] MSGID        fetchlore --help for usage
    FOLDER   me | mm | kvm | arm64   (real folders only; tag names are rejected)
    +tag     tag the whole thread:  fetchlore mm +ongoing <msgid>
             several allowed:       fetchlore kvm +next +future <msgid>
    MSGID    with or without <>, mid:, or a lore URL
  Then press $ or re-enter the folder; an old thread sorts near the bottom,
  so use  l ~s "subject words".
  Network errors from lore are retried 3 times; on final failure it says FAILED and
  nothing is indexed or tagged: just run the same command again.
  Archived thread? add  +inbox -archived.  If a sync holds the notmuch lock,
  fetchlore warns and prints the tagging command to run later.

DAILY LOOP
  1. Wait for the timer or run mail-sync, open neomutt, go to me.
  2. Reply where needed, `,a` what is done, `,n` what is next, `,m` what is cool.
  3. Skim mm, kvm, arm64 with `=` (collapse all); `,a` the boring threads.
  4. Work from .n (next); browse .N (notable) on a quiet day.

PATCHES (outside neomutt)
  b4 am -o - <message-id> | git am        apply a series from lore
  b4 shazam <message-id>                  fetch and apply with trailers
  git send-email ...                      sends through msmtp
  Message-Id is shown in the headers (`h`).

NOTMUCH FROM THE SHELL
  notmuch search tag:next                 list threads
  notmuch search 'thread:{from:me}'       threads I posted in
  notmuch count tag:mm                    counts (also tag:inbox, tag:ongoing)
  notmuch tag -next -- tag:next and date:..1month    clean old "next"
  notmuch dump > ~/.notmuch-tags.bak      back up tags (mail-sync does this)

COPY / PASTE (tmux)
  Drag with the mouse, release: text is copied (WSL: Windows clipboard via clip.exe;
  remote server: OSC 52 through your terminal). Selection stays in the current pane,
  also inside neomutt. Shift+drag bypasses tmux. Keyboard: Ctrl+b [  v  y.
  tmux reads ~/.tmux.conf only at server start; reload with: tmux source-file ~/.tmux.conf

FILES
  ~/.config/neomutt/neomuttrc       neomutt config and macros
  ~/.config/notmuch/hooks/post-new  tagging rules (source tags, inheritance, inbox)
  ~/.tmux.conf                      mouse, wheel, copy/paste
  ~/.local/bin/{lei-setup,mail-sync,fetchlore,nm-thread-tag,nm-purge,usemutt}
  ~/.config/systemd/user/mail-sync.{service,timer}
  ~/MAIL-DESIGN.agent               full design, code, and rebuild steps

TROUBLESHOOTING
  No new mail            run mail-sync; check `lei ls-search` and journalctl --user -u mail-sync
  Thread missing         is it archived or deleted? (no inbox). Try `notmuch search id:<msgid>`
  Cross-post missing     the hook tags by folder each sync; run ~/.config/notmuch/hooks/post-new
  lei returns 500        open-ended rt: range must be last, not before ")"
  Tag view not updating  press $ or re-enter the folder
  Mail won't send        msmtp -v you@example.com   and check ~/.msmtp.log
  Tags lost              notmuch restore < ~/.notmuch-tags.bak
  Sync fails to index    notmuch new was already running (lock); wait and rerun
