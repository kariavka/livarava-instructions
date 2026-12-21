---
name: LivaRava Frontend Assistant Rules
description: "Use when building or changing the Assistant or chat user interface in a LivaRava client: shared components, entry point, visual contract, active chat presentation, responsive and accessible behavior and validation. Continues ../assistant.md."
applyTo: "**/components/**/*Assistant*.{js,jsx,ts,tsx}, **/components/**/*Chat*.{js,jsx,ts,tsx}, **/components/chat/**/*.{js,jsx,ts,tsx}, **/styles/**/*.{css,scss}"
---
# LivaRava Assistant: frontend

Continues [`../assistant.md`](../assistant.md), which keeps the shared reference, naming, chat ownership, request resource context and mail privacy rules.

## Shared component architecture

- Split every integration into a reusable presentation component and a thin
  product controller. The reusable Assistant owns the dialog, header, context
  badges, introduction, message list, message actions, loading state, composer,
  keyboard interaction, and Toast placement.
- The product controller owns authentication identifiers, domain scope, API
  calls, chat restoration and creation, request cancellation, response mapping,
  and product-specific introductory copy. For Mail this controller is
  `components/mail/MailAssistant.js`.
- A shared presentation component must not import product API modules, Redux
  slices, mail/lead/domain models, or product styles. Pass all domain data and
  behavior through props and callbacks.
- Use a small portable contract. Context items have `{ id, text, title?,
  truncate? }`; messages have `{ role, content }`; product controllers provide
  lifecycle flags and `onOpenChange`, `onStart`, `onSend`, `onRetry`, and error
  callbacks.
- Keep shared files together under `components/assistant`, shared message
  renderers under `components/chat`, and all durable Assistant presentation in
  `styles/assistant.scss`. Import that stylesheet once from the application
  entry point. Do not put reusable Assistant styles in `mail.scss`,
  `business.scss`, or page-local styles.
- Treat `Assistant.js`, its shared Toast, `ChatMessageItem`, `ChatMessageBody`,
  and `assistant.scss` as one versioned copy unit when moving the experience to
  another LivaRava project. Preserve the public prop contract and class names so
  fixes can be copied between projects without a redesign.
- Keep product-specific variations declarative through props. Add a narrowly
  namespaced product override only when a real product requirement cannot be
  represented by the shared contract; do not fork the shared component for
  cosmetic differences.
- The portable implementation assumes React, Bootstrap, Next Image, and the
  shared Font Awesome setup. If a target project lacks one of these dependencies,
  adapt it behind the same component contract rather than leaking product logic
  into the presentation layer.

## Global entry point and panel

- Present Assistant as a global floating action button at the bottom-right of
  the client, independent of the current page, view, folder, or empty state.
- Keep the entry point available while the client is usable. When the panel is
  open, its own close control replaces the need for a second overlapping button.
- Open Assistant as a right-side panel that occupies the full viewport height.
- On desktop the panel must occupy at least one third of the viewport width and
  must not be narrower than 520 px. Cap it at the viewport width.
- On narrow screens use the full available width.
- Close the panel with its close button, the Escape key, or a click on the
  backdrop outside the panel.
- Preserve the underlying client state when opening and closing Assistant.

## Before a chat starts

- Follow the introductory pattern used by LivaRava Mail.
- Show the Assistant image, product-specific title, a short explanation, a
  compact **What you can do** list, and a primary **Start Chat** button.
- Explain what context the Assistant has and what the user must provide.
- Do not render the message composer until the chat has been started or an
  existing chat has been restored.
- Hide the introductory content as soon as an existing or newly created chat is
  active.

## Chat window visual contract

- Match the LivaRava Mail shell: a borderless right-edge dialog with no outer
  margin or padding, `100dvh` height, a single restrained shadow, and a
  translucent black backdrop around `rgba(0, 0, 0, 0.35)`.
- Build the panel as one full-height flex column with three stable regions:
  a non-scrolling header, one independently scrolling conversation area, and a
  non-scrolling composer at the bottom.
- Keep the header compact and separated by a bottom border. Place the Assistant
  wand icon and `Assistant` title on the left and the standard icon-only close
  button on the right. Use the Mail proportions: normal `p-3` header spacing and
  an `h5`-sized title without extra bottom margin.
- When the active chat scope benefits from visible context, show compact badges
  below the panel title and separate them from the title with a subtle line that
  spans the complete panel width. Keep the badges aligned to the header's inner
  content padding. Give the badge area identical top and bottom padding and do
  not use vertical margins that make this spacing asymmetrical. Use balanced
  spacing of about `0.5rem` around that divider so
  the title and context remain related without appearing crowded. In Mail, show
  only the selected mailbox name
  and selected message subject, without labels, sender details, separators, or
  empty-state text. Update the badges immediately when either selection changes,
  never truncate the mailbox name, truncate only a message subject that is too
  long to fit, and omit a badge when its context is absent. Use a
  restrained outline treatment with transparent background and neutral border
  and text colors; context badges must not compete with primary actions. Keep a
  small amount of breathing room below the title/context group before the
  header divider.
- In Business, show the context as **Business → selected project → active section →
  selected object**, in that order. Business is the product root and is always
  present; append the project name when selected, then the active section
  (for example **Leads**), then the name of the current lead, product, invoice,
  property, advertisement, or other selected object. A section is a context
  level even when no individual object is selected. Do not display the word
  **Scope** or a **Scope:** prefix in the interface.
  Accumulate the active hierarchy, not a history of visited records. Leaving
  an object removes that level while retaining the product and selected
  project. Ignore stale Redux records whose IDs do not match the active route.
  Keep the global entry point available without a selected project, allow a
  general conversation, and keep the panel open across page navigation while
  updating its context. Displaying a record in the context hierarchy does not grant the model
  access: send only resource types supported by the server's context contract.
- Visual context is not model context. Do not automatically add the displayed
  mailbox or message data to Chat requests unless that exact payload has been
  separately disclosed and approved.
- Do not wrap the complete chat in another card or add stacked decorative
  borders, rounded panel corners, or ornamental header treatments.
- Keep one visible divider below the complete header area, including its context
  badges, so the title and context remain clearly separated from chat content.
- Use the Mail surface hierarchy: the header and composer use the normal body
  surface, while the independently scrolling conversation uses Bootstrap's
  light neutral surface with compact `p-2` padding and a small consistent gap.
  Render Assistant response text directly on that surface. Use a restrained
  light-gray user bubble (`#dddddd`) with small padding and rounded corners.
- Limit a message content block to approximately 92% of the available chat
  width so alignment remains visible and long content stays readable.
- Keep conversation spacing compact and consistent with the Business reference:
  small message margins, `0.875rem` message text, and `1.45` line height.
- Keep the composer on the normal solid surface with a single top border and
  `p-3` spacing. Follow the Mail control layout: a full-width textarea above a
  full-width primary Send button with a small gap. Start the textarea at about
  three rows; it may grow within a reasonable limit, after which it should
  scroll internally. Include the send icon when the product already uses the
  shared Font Awesome icon set.
- The conversation area must own vertical scrolling. Opening the panel,
  restoring history, or receiving a response should reveal the latest message
  without scrolling the underlying page.
- The introductory state should be centered inside the scrolling middle region
  and use the same panel shell as the active chat so the window does not jump
  when chat starts. Use the Mail proportions: an 80 px Assistant image, an
  `h6`-sized product title, short muted copy with a readable maximum width around
  28rem, a light bordered capabilities block, and a compact primary Start Chat
  button. Keep the capabilities heading subtle, uppercase, about 10 px, with
  modest letter spacing.
- Place Toasts above the panel content, centered at the top of the viewport, and
  ensure the dialog does not clip them.
- Keep durable presentation in the owning stylesheet and use shared
  `.chat-*` / `.assistant-*` classes. Avoid duplicating these rules as inline
  styles across products.
- Preserve the desktop width contract: at least one third of the viewport and
  at least 520 px, capped at the viewport width. At mobile breakpoints, use the
  full viewport width and retain access to the close button and composer.

## Active chat presentation

- Reuse `ChatMessageItem` and `ChatMessageBody` behavior from LivaRava Business.
- Align user messages to the right and Assistant responses to the left.
- Do not add speaker headings to message bubbles.
- Render Assistant responses directly on the chat surface. Do not add a separate
  background, border, rounded bubble, or container padding around Assistant
  response text. A contrasting bubble may remain for user messages.
- Use a compact `0.875rem` font size with approximately `1.45` line height for
  message content in every Assistant. Keep the composer, buttons, panel title,
  and introductory screen at their normal component sizes unless a product has
  a specific accessibility requirement.
- Render Assistant message content as Markdown with a maintained parser and
  safe defaults: bold and italic emphasis, paragraphs, lists, links, quotes,
  responsive tables, and fenced code blocks. Preserve line breaks so labels
  such as **Priority:**, **Action:**, **Reason:**, and **Next:** remain readable.
- Use Markdown within response content when it improves readability, including
  bold emphasis for key recommendations and labels. If the API requires JSON,
  keep the envelope valid and put Markdown only inside the content string.
- Keep user messages literal. Copy the original message content, preserving its
  Markdown source. Do not execute raw HTML or allow unsafe link protocols.
- Use `livarava-mail/components/chat/ChatMessageBody.js` as the Markdown
  rendering reference and preserve the shared responsive table presentation.
- Provide the shared copy, retry, like, and dislike controls where applicable.
- Keep message actions visually quiet and reveal them on hover, while ensuring
  the latest applicable actions remain discoverable.
- Use the shared Assistant ready/loading image and animation.
- Keep the composer fixed below the scrollable history and support
  Ctrl/Cmd+Enter to send.
- Display failures through the project's standard error Toast, visually distinct
  from informational Toasts. Keep actionable errors visible until dismissed.

## Responsive and accessible behavior

- Use a semantic dialog with an accessible title, close label, live status for
  loading, and correct focus behavior.
- Keep keyboard navigation inside the chat from triggering global mail
  shortcuts.
- Ensure controls have accessible names even when their visible UI is icon-only.
- Preserve readable message widths, table scrolling, and composer access at all
  supported viewport sizes.

## Validation

- Verify a new chat, restored chat, mailbox switch, page reload, send, retry,
  copy, close button, Escape, backdrop click, empty state, and API failure.
- Verify that changing scope cannot display history from another user or
  mailbox.
- Confirm that no mailbox or message data is added to Chat requests beyond the
  explicitly approved payload.
- Run the repository's lint, tests, and production build. Test the panel at
  desktop one-third width and mobile full width.
