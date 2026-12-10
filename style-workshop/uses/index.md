# Uses

This is the one list of the entries the workshop covers: the global style, the conversation style, and 17 uses in four families. Each entry has its own file in this folder; you open it only when you work on that entry.

| File | Family | What the user writes |
|---|---|---|
| [global.md](global.md) | apart | What stays the same in everything they write: words, rhythm, turns of phrase. |
| [conversation.md](conversation.md) | apart | Not their own writing: how they want Claude to talk to them (reply length, jargon, formality, frankness). |
| [email.md](email.md) | Messages and letters | Emails, from a quick reply to a careful request. |
| [short-message.md](short-message.md) | Messages and letters | Text messages and chat messages. |
| [customer-reply.md](customer-reply.md) | Messages and letters | Answers to customers: questions, complaints, reviews. |
| [formal-letter.md](formal-letter.md) | Messages and letters | Letters to an administration, a landlord, a bank or an insurer. |
| [social-post.md](social-post.md) | Audience and sales | Posts and captions on social networks, and replies to comments. |
| [video-script.md](video-script.md) | Audience and sales | Video scripts and voice-overs, written to be heard. |
| [website.md](website.md) | Audience and sales | Website text: home page, about page, services, questions and answers. |
| [sales.md](sales.md) | Audience and sales | Texts that sell: sales pages, product sheets, ads, newsletters. |
| [description.md](description.md) | Audience and sales, typed | Descriptions that let the reader picture a place, an object or an event: listings, menus, event pages. |
| [storytelling.md](storytelling.md) | Stories and long texts | Stories, personal development and psychology: what happened, and what it taught. |
| [article.md](article.md) | Stories and long texts | Articles and blog posts that explain, argue or give an opinion. |
| [biography.md](biography.md) | Stories and long texts | Bios and life stories, the user's own or someone else's. |
| [speech.md](speech.md) | Stories and long texts | Speeches and talks given aloud: toasts, presentations, ceremonies. |
| [resume.md](resume.md) | Work and school | CV, cover letter and professional profile. |
| [portfolio.md](portfolio.md) | Work and school | Presenting their own work: project pages, case studies. |
| [documentation.md](documentation.md) | Work and school | Documentation and instructions: guides, manuals, how-tos. |
| [school.md](school.md) | Work and school | School and university work: essays, reports, assignments. |

## The two entries apart

**`global`** is the base: what holds whatever the user writes. It is the recommended starting point because every use built after it then holds only what differs from it, which keeps the use files short.

**`conversation`** is not "write like me" but "talk to me like this". It lands in a rules file loaded at every message, and not in `my-style`, because a skill loads only on demand while this style applies to every reply. It follows a short path of its own, described in [../steps/1-scope.md](../steps/1-scope.md).

What each entry produces, and when there is no `my-style` at all, is in [../steps/5-write-and-install.md](../steps/5-write-and-install.md#writing-the-files).

You offer both at step 1, apart from the four families.

## Families and the question tool

The families exist so that choosing uses fits the question tool, whose limits are in the Questions rule of [../SKILL.md](../SKILL.md): the four families fit in one question, and the four uses of most families in one question each. Audience and sales holds five, one more than a question can show, so `description` (marked "typed" in the table) is not among its choices; you name it in that question's text, so the user knows to type it in the free field. A numbered list has no limit on choices, so there you show all five.

## Neighbouring uses

Some texts sit between two uses. Whether you match what the user types to a use or file one of their texts, these criteria decide when the user says nothing, and the use files only point here. Reason: a line drawn in two use files ends up drawn two ways, and the same text then lands in different exercises or under a different use from one workshop to the next. When the user says where a text goes ("these are my emails"), their choice wins, since the style follows their own categories.

- `social-post` or `customer-reply`: a reply under the user's own post belongs to `social-post`; a reply to a review on a review site or a shop page, or to a customer's own message, belongs to `customer-reply`.
- `email` or `customer-reply`: a reply to a customer belongs to `customer-reply` whatever the channel (email, text, review); a message the user sends a client on their own initiative belongs to `email`.
- `email` or `sales`: an email to one person belongs to `email`; an email sent to a list to make people buy or come back belongs to `sales`.
- `website` or `sales`: a sales page sits on a website, but it belongs to `sales`, because its text asks the reader to buy, sign up or give; the about page, the services page and the questions and answers belong to `website`.
- `description` or `sales`: a text that lets the reader picture one place, one used object or one event belongs to `description`; the sheet or the ad for what the user makes or sells as their trade belongs to `sales`.
- `social-post` or `video-script`: the caption under a video belongs to `social-post`; the words said in the video belong to `video-script`.
- `biography`, `resume` or `portfolio`: a text about the person belongs to `biography`, or to `resume` when it is written to get a job or a client; a text about one piece of work, or a set of them, belongs to `portfolio`; an about page on a portfolio site is a bio, not `website`.
- `storytelling` or `article`: a text built around a lived scene and what it taught belongs to `storytelling`; a text built around an idea, where a scene is only an example, belongs to `article`.

## A use that is not on the list

At any question, the free field lets the user name a use in their own words. You match what they type to the closest entry and check the match with them, since a wrong match sends them through exercises made for another kind of text. When no entry fits, you say so and offer the closest one or the global style; you do not make up a use that has no file here. Reason: each use file holds the recipe for that use's exercises, and exercises improvised without one teach little about the user.
