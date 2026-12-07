# all services: API reference

Generated from the irnoti API reference. Every call is a thin wrapper over one HTTP endpoint (`https://api.irnoti.com/v1` + path). *Scope* is the API-key scope the call needs; *sandbox* means an `irn_test_…` key works.

## sms

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.sms().sos(json!({…})).await` | `POST /sms/sos` | `sms.send` | — | ارسال تضمین‌شده (SOS) |
| `irnoti.sms().send(json!({…})).await` | `POST /sms/send` | `sms.send` | yes | ارسال پیامک |
| `irnoti.sms().quote(json!({…})).await` | `POST /sms/quote` | `sms.read` | yes | برآورد هزینه |
| `irnoti.sms().pattern(json!({…})).await` | `POST /sms/pattern` | `sms.send` | yes | ارسال پترن (قالب) |
| `irnoti.sms().list_messages(json!({…})).await` | `GET /sms/messages` | `sms.read` | yes | فهرست پیام‌ها |
| `irnoti.sms().get_message("id").await` | `GET /sms/messages/{id}` | `sms.read` | yes | جزئیات یک پیام |
| `irnoti.sms().list_lines().await` | `GET /sms/lines` | `sms.read` | — | خطوط من |
| `irnoti.sms().scheduled().await` | `GET /sms/scheduled` | `sms.read` | — | ارسال‌های زمان‌بندی‌شده و تدریجی |
| `irnoti.sms().cancel_batch("id").await` | `POST /sms/batches/{id}/cancel` | `sms.send` | — | لغو دستهٔ زمان‌بندی‌شده |
| `irnoti.sms().batch_pause("id").await` | `POST /sms/batches/{id}/pause` | `sms.send` | — | توقف ارسال تدریجی |
| `irnoti.sms().batch_resume("id").await` | `POST /sms/batches/{id}/resume` | `sms.send` | — | ادامهٔ ارسال تدریجی |
| `irnoti.sms().check("id").await` | `POST /sms/messages/{id}/check` | `sms.read` | — | استعلام فوری وضعیت تحویل |

## phonebook

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.phonebook().list_groups().await` | `GET /phonebook/groups` | `phonebook.read` | — | گروه‌های دفترچه تلفن |
| `irnoti.phonebook().create_group(json!({…})).await` | `POST /phonebook/groups` | `phonebook.write` | — | ساخت گروه |
| `irnoti.phonebook().add_contacts("id", json!({…})).await` | `POST /phonebook/groups/{id}/contacts` | `phonebook.write` | — | افزودن مخاطب |
| `irnoti.phonebook().get_group("id").await` | `GET /phonebook/groups/{id}` | `phonebook.read` | — | جزئیات گروه |
| `irnoti.phonebook().update_group("id", json!({…})).await` | `PATCH /phonebook/groups/{id}` | `phonebook.write` | — | ویرایش گروه |
| `irnoti.phonebook().delete_group("id").await` | `DELETE /phonebook/groups/{id}` | `phonebook.write` | — | حذف گروه |
| `irnoti.phonebook().list_group_contacts("id", json!({…})).await` | `GET /phonebook/groups/{id}/contacts` | `phonebook.read` | — | مخاطبین یک گروه |
| `irnoti.phonebook().import_contacts("id", json!({…})).await` | `POST /phonebook/groups/{id}/import` | `phonebook.write` | — | درون‌ریزی مخاطب از فایل |
| `irnoti.phonebook().add_group_members("id", json!({…})).await` | `POST /phonebook/groups/{id}/members` | `phonebook.write` | — | افزودن مخاطب موجود به گروه |
| `irnoti.phonebook().remove_group_member("id", "contactId").await` | `DELETE /phonebook/groups/{id}/contacts/{contactId}` | `phonebook.write` | — | خروج یک مخاطب از گروه |
| `irnoti.phonebook().remove_group_members("id", json!({…})).await` | `POST /phonebook/groups/{id}/members/remove` | `phonebook.write` | — | خروج چند مخاطب از گروه |
| `irnoti.phonebook().list_contacts(json!({…})).await` | `GET /phonebook/contacts` | `phonebook.read` | — | همهٔ مخاطبان |
| `irnoti.phonebook().create_contact(json!({…})).await` | `POST /phonebook/contacts` | `phonebook.write` | — | ساخت مخاطب |
| `irnoti.phonebook().delete_contacts(json!({…})).await` | `POST /phonebook/contacts/delete` | `phonebook.write` | — | حذف گروهی مخاطبان |
| `irnoti.phonebook().update_contact("id", json!({…})).await` | `PATCH /phonebook/contacts/{id}` | `phonebook.write` | — | ویرایش مخاطب |
| `irnoti.phonebook().delete_contact("id").await` | `DELETE /phonebook/contacts/{id}` | `phonebook.write` | — | حذف مخاطب |

## broker

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.broker().list().await` | `GET /broker/bots` | `broker.read` | — | فهرست سرویس‌ها |
| `irnoti.broker().get("id").await` | `GET /broker/bots/{id}` | `broker.read` | — | مشاهدهٔ یک ربات |
| `irnoti.broker().create(json!({…})).await` | `POST /broker/bots` | `broker.write` | — | ثبت سرویس |
| `irnoti.broker().rename("id", json!({…})).await` | `PATCH /broker/bots/{id}` | `broker.write` | — | ویرایش نام |
| `irnoti.broker().replace_token("id", json!({…})).await` | `PUT /broker/bots/{id}/token` | `broker.write` | — | تعویض توکن |
| `irnoti.broker().rotate("id").await` | `POST /broker/bots/{id}/rotate` | `broker.write` | — | لینک جدید |
| `irnoti.broker().delete("id").await` | `DELETE /broker/bots/{id}` | `broker.write` | — | حذف ربات |
| `irnoti.broker().request("id", json!({…})).await` | `POST /broker/bots/{id}/request` | `broker.request` | — | ارسال درخواست به تلگرام |
| `irnoti.broker().get_updates("id", json!({…})).await` | `POST /broker/bots/{id}/updates` | `broker.request` | — | دریافت درخواست‌ها (Polling) |
| `irnoti.broker().get_webhook("id").await` | `GET /broker/bots/{id}/webhook` | `broker.read` | — | وضعیت وب‌هوک |
| `irnoti.broker().set_webhook("id", json!({…})).await` | `PUT /broker/bots/{id}/webhook` | `broker.write` | — | تنظیم آدرس بازگشتی (وب‌هوک) |
| `irnoti.broker().delete_webhook("id").await` | `DELETE /broker/bots/{id}/webhook` | `broker.write` | — | حذف وب‌هوک |
| `irnoti.broker().move_("id", json!({…})).await` | `POST /broker/bots/{id}/move` | `broker.write` | — | انتقال ربات به پروژه |

## wallet

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.wallet().get().await` | `GET /wallet` | `wallet.read` | — | اعتبار |
| `irnoti.wallet().transactions(json!({…})).await` | `GET /wallet/transactions` | `wallet.read` | — | تراکنش‌های کیف پول |

## email

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.email().send(json!({…})).await` | `POST /email/send` | `email.send` | — | ارسال ایمیل |
| `irnoti.email().get_status("id").await` | `GET /email/outbound/{id}` | `email.read` | — | وضعیت و رویدادهای یک ایمیل |
| `irnoti.email().list_outbound(json!({…})).await` | `GET /email/outbound` | `email.read` | — | فهرست ایمیل‌های ارسالی |
| `irnoti.email().cancel("id").await` | `POST /email/outbound/{id}/cancel` | `email.send` | — | لغو ایمیل زمان‌بندی‌شده |
| `irnoti.email().otp(json!({…})).await` | `GET /email/otp` | `email.read` | — | آخرین کدهای تأیید در صندوق |
| `irnoti.email().otp_wait(json!({…})).await` | `GET /email/otp/wait` | `email.read` | — | انتظار برای کد تأیید جدید |
| `irnoti.email().list_messages(json!({…})).await` | `GET /email/messages` | `email.read` | — | فهرست نامه‌های دریافتی |
| `irnoti.email().get_message("id", json!({…})).await` | `GET /email/messages/{id}` | `email.read` | — | خواندن یک نامه |
| `irnoti.email().message_actions(json!({…})).await` | `POST /email/messages/actions` | `email.manage` | — | عملیات روی نامه‌ها |
| `irnoti.email().list_domains().await` | `GET /email/domains` | `email.read` | — | فهرست دامنه‌ها |
| `irnoti.email().add_domain(json!({…})).await` | `POST /email/domains` | `email.manage` | — | افزودن دامنه |
| `irnoti.email().check_domain("id").await` | `POST /email/domains/{id}/check` | `email.manage` | — | بررسی رکوردهای DNS |
| `irnoti.email().create_mailbox(json!({…})).await` | `POST /email/mailboxes` | `email.manage` | — | ساخت صندوق سازمانی |
| `irnoti.email().put_template(json!({…})).await` | `PUT /email/templates` | `email.manage` | — | ساخت یا بروزرسانی قالب |
| `irnoti.email().add_suppression(json!({…})).await` | `POST /email/suppressions` | `email.manage` | — | افزودن به فهرست ممنوعه |
| `irnoti.email().me().await` | `GET /email/me` | `email.read` | — | وضعیت اشتراک و مصرف ایمیل |
| `irnoti.email().info().await` | `GET /email/info` | `email.read` | — | نشانی SMTP و رویدادهای وب‌هوک |
| `irnoti.email().report(json!({…})).await` | `GET /email/report` | `email.read` | — | گزارش مصرف و کیفیت ارسال |
| `irnoti.email().outbound_csv(json!({…})).await` | `GET /email/outbound.csv` | `email.read` | — | خروجی CSV ارسال‌ها |
| `irnoti.email().counts(json!({…})).await` | `GET /email/counts` | `email.read` | — | تعداد خوانده‌نشده‌ها |
| `irnoti.email().thread("threadId").await` | `GET /email/threads/{threadId}` | `email.read` | — | رشتهٔ گفتگو |
| `irnoti.email().check(json!({…})).await` | `POST /email/check` | `email.send` | — | اسپم‌سنج پیش از ارسال |
| `irnoti.email().check_sender("id").await` | `POST /email/messages/{id}/check-sender` | `email.read` | — | بررسی اصالت فرستنده |
| `irnoti.email().save_draft(json!({…})).await` | `POST /email/drafts` | `email.manage` | — | ذخیرهٔ پیش‌نویس |
| `irnoti.email().empty_folder(json!({…})).await` | `POST /email/messages/empty` | `email.manage` | — | خالی‌کردن سطل زباله یا هرزنامه |
| `irnoti.email().sync(json!({…})).await` | `POST /email/sync` | `email.read` | — | همگام‌سازی فوری صندوق |
| `irnoti.email().list_mailboxes().await` | `GET /email/mailboxes` | `email.read` | — | فهرست صندوق‌ها |
| `irnoti.email().mailbox_settings("id").await` | `GET /email/mailboxes/{id}/settings` | `email.read` | — | تنظیمات اتصال نرم‌افزار ایمیل |
| `irnoti.email().update_mailbox("id", json!({…})).await` | `PATCH /email/mailboxes/{id}` | `email.manage` | — | ویرایش صندوق |
| `irnoti.email().reset_mailbox_password("id", json!({…})).await` | `POST /email/mailboxes/{id}/password` | `email.manage` | — | رمز جدید صندوق |
| `irnoti.email().delete_mailbox("id").await` | `DELETE /email/mailboxes/{id}` | `email.manage` | — | حذف صندوق |
| `irnoti.email().get_domain("id").await` | `GET /email/domains/{id}` | `email.read` | — | جزئیات دامنه و رکوردهای DNS |
| `irnoti.email().set_catch_all("id", json!({…})).await` | `PUT /email/domains/{id}/catch-all` | `email.manage` | — | تنظیم Catch-all |
| `irnoti.email().delete_domain("id").await` | `DELETE /email/domains/{id}` | `email.manage` | — | حذف دامنه |
| `irnoti.email().list_aliases("id").await` | `GET /email/domains/{id}/aliases` | `email.read` | — | فهرست نام‌های مستعار |
| `irnoti.email().add_alias("id", json!({…})).await` | `POST /email/domains/{id}/aliases` | `email.manage` | — | افزودن نام مستعار |
| `irnoti.email().update_alias("id", json!({…})).await` | `PATCH /email/aliases/{id}` | `email.manage` | — | ویرایش مقصدهای نام مستعار |
| `irnoti.email().delete_alias("id").await` | `DELETE /email/aliases/{id}` | `email.manage` | — | حذف نام مستعار |
| `irnoti.email().list_contacts(json!({…})).await` | `GET /email/contacts` | `email.read` | — | فهرست مخاطبین |
| `irnoti.email().add_contact(json!({…})).await` | `POST /email/contacts` | `email.manage` | — | افزودن مخاطب |
| `irnoti.email().update_contact("id", json!({…})).await` | `PATCH /email/contacts/{id}` | `email.manage` | — | ویرایش مخاطب |
| `irnoti.email().delete_contact("id").await` | `DELETE /email/contacts/{id}` | `email.manage` | — | حذف مخاطب |
| `irnoti.email().contacts_csv().await` | `GET /email/contacts.csv` | `email.read` | — | خروجی CSV مخاطبین |
| `irnoti.email().import_contacts_csv(json!({…})).await` | `POST /email/contacts/import/csv` | `email.manage` | — | ورود مخاطبین از CSV |
| `irnoti.email().import_contacts_vcard(json!({…})).await` | `POST /email/contacts/import/vcard` | `email.manage` | — | ورود مخاطبین از vCard |
| `irnoti.email().list_labels().await` | `GET /email/labels` | `email.read` | — | فهرست برچسب‌ها |
| `irnoti.email().add_label(json!({…})).await` | `POST /email/labels` | `email.manage` | — | ساخت برچسب |
| `irnoti.email().update_label("id", json!({…})).await` | `PATCH /email/labels/{id}` | `email.manage` | — | ویرایش برچسب |
| `irnoti.email().delete_label("id").await` | `DELETE /email/labels/{id}` | `email.manage` | — | حذف برچسب |
| `irnoti.email().list_rules().await` | `GET /email/rules` | `email.read` | — | فهرست قوانین |
| `irnoti.email().add_rule(json!({…})).await` | `POST /email/rules` | `email.manage` | — | ساخت قانون |
| `irnoti.email().update_rule("id", json!({…})).await` | `PATCH /email/rules/{id}` | `email.manage` | — | ویرایش قانون |
| `irnoti.email().delete_rule("id").await` | `DELETE /email/rules/{id}` | `email.manage` | — | حذف قانون |
| `irnoti.email().list_templates().await` | `GET /email/templates` | `email.read` | — | فهرست قالب‌ها |
| `irnoti.email().delete_template("id").await` | `DELETE /email/templates/{id}` | `email.manage` | — | حذف قالب |
| `irnoti.email().list_suppressions().await` | `GET /email/suppressions` | `email.read` | — | فهرست ممنوعه |
| `irnoti.email().remove_suppression(json!({…})).await` | `DELETE /email/suppressions` | `email.manage` | — | خارج‌کردن از فهرست ممنوعه |
| `irnoti.email().list_otp_relays().await` | `GET /email/otp-relays` | `email.read` | — | فهرست بازارسال کد تأیید |
| `irnoti.email().add_otp_relay(json!({…})).await` | `POST /email/otp-relays` | `email.manage` | — | ساخت بازارسال کد تأیید |
| `irnoti.email().verify_otp_relay("id", json!({…})).await` | `POST /email/otp-relays/{id}/verify` | `email.manage` | — | تأیید مقصد بازارسال |
| `irnoti.email().resend_otp_relay("id").await` | `POST /email/otp-relays/{id}/resend` | `email.manage` | — | ارسال دوباره کد تأیید مقصد |
| `irnoti.email().test_otp_relay("id").await` | `POST /email/otp-relays/{id}/test` | `email.manage` | — | ارسال آزمایشی |
| `irnoti.email().toggle_otp_relay("id", json!({…})).await` | `PATCH /email/otp-relays/{id}` | `email.manage` | — | روشن یا خاموش کردن بازارسال |
| `irnoti.email().delete_otp_relay("id").await` | `DELETE /email/otp-relays/{id}` | `email.manage` | — | حذف بازارسال |
| `irnoti.email().sender_icon("domain").await` | `GET /email/sender-icon/{domain}` | `email.read` | — | آیکن فرستنده |

## tts

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.tts().say_get(json!({…})).await` | `GET /tts/say` | `tts.say` | yes | تبدیل متن به گفتار (GET) |
| `irnoti.tts().say_post(json!({…})).await` | `POST /tts/say` | `tts.say` | yes | تبدیل متن به گفتار (POST) |
| `irnoti.tts().info().await` | `GET /public/tts/info` | — | — | صداها، قالب‌ها و تعرفهٔ TTS |

## ai

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.ai().models().await` | `GET /ai/models` | `ai.read` | — | فهرست مدل‌های هوش مصنوعی |
| `irnoti.ai().balance().await` | `GET /ai/balance` | `ai.read` | — | موجودی اعتبار هوش مصنوعی |
| `irnoti.ai().chat(json!({…})).await` | `POST /ai/chat/completions` | `ai.chat` | — | گفتگو با مدل (Chat Completions) |
| `irnoti.ai().images(json!({…})).await` | `POST /ai/images/generations` | `ai.image` | — | ساخت تصویر |
| `irnoti.ai().embeddings(json!({…})).await` | `POST /ai/embeddings` | `ai.embed` | — | بردار معنایی (Embedding) |
| `irnoti.ai().moderations(json!({…})).await` | `POST /ai/moderations` | `ai.moderate` | — | پایش محتوا (Moderation) |
| `irnoti.ai().transcriptions(json!({…})).await` | `POST /ai/audio/transcriptions` | `ai.stt` | — | تبدیل گفتار به متن |
| `irnoti.ai().decisions(json!({…})).await` | `POST /ai/decisions` | `ai.decide` | — | تصمیم‌گیری (پرسش نوع‌دار) |
| `irnoti.ai().rerank(json!({…})).await` | `POST /ai/rerank` | `ai.rerank` | — | مرتب‌سازی بر اساس ربط (Rerank) |
| `irnoti.ai().audio(json!({…})).await` | `POST /ai/audio/generations` | `ai.audio` | — | ساخت موسیقی و افکت صوتی |

## video

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.video().models().await` | `GET /video/models` | `video.read` | — | فهرست مدل‌های ویدئو |
| `irnoti.video().create(json!({…})).await` | `POST /video/jobs` | `video.create` | — | ثبت درخواست ساخت ویدئو |
| `irnoti.video().list(json!({…})).await` | `GET /video/jobs` | `video.read` | — | فهرست ویدئوها |
| `irnoti.video().get("id").await` | `GET /video/jobs/{id}` | `video.read` | — | وضعیت یک ویدئو |
| `irnoti.video().cancel("id").await` | `POST /video/jobs/{id}/cancel` | `video.create` | — | لغو ساخت ویدئو |
| `irnoti.video().file("id").await` | `GET /video/jobs/{id}/file` | `video.read` | — | دریافت فایل ویدئو |

## verify

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.verify().info().await` | `GET /verify/info` | `verify.read` | — | قیمت هر تأیید |
| `irnoti.verify().create(json!({…})).await` | `POST /verify/sessions` | `verify.send` | yes | شروع نشست تأیید |
| `irnoti.verify().list(json!({…})).await` | `GET /verify/sessions` | `verify.read` | — | فهرست نشست‌های تأیید |
| `irnoti.verify().get("id").await` | `GET /verify/sessions/{id}` | `verify.read` | — | وضعیت یک نشست |
| `irnoti.verify().cancel("id").await` | `POST /verify/sessions/{id}/cancel` | `verify.send` | — | لغو نشست |
| `irnoti.verify().stats().await` | `GET /verify/stats` | `verify.read` | — | آمار تأیید |
| `irnoti.verify().public_info("token").await` | `GET /verify/{token}` | — | — | اطلاعات صفحهٔ تأیید |
| `irnoti.verify().public_confirm("token", json!({…})).await` | `POST /verify/{token}/confirm` | — | — | تأیید نشست با کاربر |
| `irnoti.verify().public_resend("token").await` | `POST /verify/{token}/resend` | — | — | ارسال دوبارهٔ کد |

## services

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.services().availability().await` | `GET /services/availability` | `sms.read` | — | سرویس‌های فعال |
| `irnoti.services().prices().await` | `GET /services/prices` | `sms.read` | — | تعرفهٔ سرویس‌ها |
| `irnoti.services().intl_rates().await` | `GET /services/international/rates` | `sms.read` | — | نرخ پیامک بین‌المللی |
| `irnoti.services().voicefiles().await` | `GET /services/voicefile/files` | `sms.read` | — | پیام‌های صوتی آماده |
| `irnoti.services().smart_apps().await` | `GET /services/smart/apps` | `sms.read` | — | اپ‌های اعلان برای ارسال هوشمند |
| `irnoti.services().route("product").await` | `GET /services/{product}/route` | `sms.read` | — | خط ارسال سرویس |
| `irnoti.services().audience("product").await` | `GET /services/{product}/audience` | `sms.read` | — | تعداد مخاطب موجود |
| `irnoti.services().quote("product", json!({…})).await` | `POST /services/{product}/quote` | `sms.read` | — | برآورد قیمت سفارش |
| `irnoti.services().create("product", json!({…})).await` | `POST /services/{product}` | `sms.send` | — | ثبت سفارش سرویس |
| `irnoti.services().list("product").await` | `GET /services/{product}` | `sms.read` | — | سفارش‌های یک سرویس |
| `irnoti.services().get("product", "id").await` | `GET /services/{product}/{id}` | `sms.read` | — | جزئیات سفارش |
| `irnoti.services().refresh("product", "id").await` | `POST /services/{product}/{id}/refresh` | `sms.read` | — | به‌روزرسانی وضعیت سفارش |
| `irnoti.services().cancel("product", "id").await` | `POST /services/{product}/{id}/cancel` | `sms.send` | — | لغو سفارش |

## voip

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip().price().await` | `GET /voip/price` | `sms.read` | — | تعرفهٔ تماس |
| `irnoti.voip().call(json!({…})).await` | `POST /voip/calls` | `sms.send` | — | برقراری تماس (Click-to-Call) |
| `irnoti.voip().calls(json!({…})).await` | `GET /voip/calls` | `sms.read` | — | تاریخچهٔ تماس‌ها |
| `irnoti.voip().otp().await` | `POST /voip/otp` | `sms.send` | — | کد تأیید صوتی |
| `irnoti.voip().live().await` | `GET /voip/live` | `sms.read` | — | تماس‌های زنده |

## linkTracker

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.link_tracker().send(json!({…})).await` | `POST /link-tracker/send` | `sms.send` | — | ارسال با لینک کوتاه ردیابی‌شده |
| `irnoti.link_tracker().holdouts().await` | `GET /link-tracker/holdouts` | `sms.read` | — | آزمون‌های در انتظار تصمیم |
| `irnoti.link_tracker().holdout_now("id").await` | `POST /link-tracker/holdouts/{id}/send-now` | `sms.send` | — | تعیین فوری برندهٔ آزمون |
| `irnoti.link_tracker().campaigns().await` | `GET /link-tracker/campaigns` | `sms.read` | — | کمپین‌های لینک‌دار |
| `irnoti.link_tracker().campaign("batchId").await` | `GET /link-tracker/campaigns/{batchId}` | `sms.read` | — | گزارش کمپین لینک‌دار |

## numberBanks

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.number_banks().list().await` | `GET /number-banks` | `sms.read` | — | فهرست بانک‌های شماره |
| `irnoti.number_banks().facets("id").await` | `GET /number-banks/{id}/facets` | `sms.read` | — | فیلترهای بانک |
| `irnoti.number_banks().quote(json!({…})).await` | `POST /number-banks/quote` | `sms.read` | — | برآورد هزینهٔ ارسال از بانک |
| `irnoti.number_banks().send(json!({…})).await` | `POST /number-banks/send` | `sms.send` | — | ارسال به شماره‌های بانک |

## projectSms

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.project_sms().send(json!({…})).await` | `POST /project-sms/send` | `project.sms.send` | — | ارسال پیامک پروژه |
| `irnoti.project_sms().pattern(json!({…})).await` | `POST /project-sms/pattern` | `project.sms.send` | — | ارسال پترن پروژه |
| `irnoti.project_sms().quote(json!({…})).await` | `POST /project-sms/quote` | `project.sms.read` | — | برآورد هزینهٔ پیامک پروژه |
| `irnoti.project_sms().messages(json!({…})).await` | `GET /project-sms/messages` | `project.sms.read` | — | پیام‌های پروژه |
| `irnoti.project_sms().usage(json!({…})).await` | `GET /project-sms/usage` | `project.sms.read` | — | مصرف بستهٔ پروژه |

## bots

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.bots().info().await` | `GET /botbuilder/info` | `bot.read` | — | اطلاعات ربات‌ساز |
| `irnoti.bots().list(json!({…})).await` | `GET /botbuilder/bots` | `bot.read` | — | فهرست ربات‌ها |
| `irnoti.bots().get("id").await` | `GET /botbuilder/bots/{id}` | `bot.read` | — | جزئیات ربات |
| `irnoti.bots().customers("id", json!({…})).await` | `GET /botbuilder/bots/{id}/customers` | `bot.read` | — | مشتریان ربات |
| `irnoti.bots().subscribers("id", json!({…})).await` | `GET /botbuilder/bots/{id}/subscribers` | `bot.read` | — | مشترکین ربات |
| `irnoti.bots().messages("id", json!({…})).await` | `GET /botbuilder/bots/{id}/messages` | `bot.read` | — | پیام‌های ارسالی ربات |
| `irnoti.bots().stats("id").await` | `GET /botbuilder/bots/{id}/stats` | `bot.read` | — | آمار ارسال ربات |
| `irnoti.bots().shop_orders("id", json!({…})).await` | `GET /botbuilder/bots/{id}/shop/orders` | `bot.read` | — | سفارش‌های فروشگاه ربات |
| `irnoti.bots().shop_stats("id").await` | `GET /botbuilder/bots/{id}/shop/stats` | `bot.read` | — | آمار فروشگاه ربات |
| `irnoti.bots().send("id", json!({…})).await` | `POST /botbuilder/bots/{id}/send` | `bot.send` | — | ارسال پیام از ربات |
| `irnoti.bots().otp("id", json!({…})).await` | `POST /botbuilder/bots/{id}/otp` | `bot.send` | — | ارسال کد تأیید از ربات |

## push

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.push().list_apps(json!({…})).await` | `GET /sdk-apps` | `broker.read` | — | فهرست اپ‌های پوش |
| `irnoti.push().get_app("id").await` | `GET /sdk-apps/{id}` | `broker.read` | — | جزئیات اپ پوش |
| `irnoti.push().create_app(json!({…})).await` | `POST /sdk-apps` | `broker.write` | — | ساخت اپ پوش |
| `irnoti.push().update_app("id", json!({…})).await` | `PATCH /sdk-apps/{id}` | `broker.write` | — | ویرایش اپ پوش |
| `irnoti.push().app_credential("id", json!({…})).await` | `PUT /sdk-apps/{id}/credential` | `broker.write` | — | جایگزینی اعتبارنامهٔ Firebase |
| `irnoti.push().rotate_app("id").await` | `POST /sdk-apps/{id}/rotate-key` | `broker.write` | — | چرخش کلید عمومی |
| `irnoti.push().move_app("id", json!({…})).await` | `POST /sdk-apps/{id}/move` | `broker.write` | — | انتقال اپ به پروژه |
| `irnoti.push().delete_app("id").await` | `DELETE /sdk-apps/{id}` | `broker.write` | — | حذف اپ پوش |
| `irnoti.push().list_devices("id", json!({…})).await` | `GET /sdk-apps/{id}/devices` | `broker.read` | — | دستگاه‌های اپ |
| `irnoti.push().device("id", "deviceId").await` | `GET /sdk-apps/{id}/devices/{deviceId}` | `broker.read` | — | جزئیات دستگاه |
| `irnoti.push().delete_device("id", "deviceId").await` | `DELETE /sdk-apps/{id}/devices/{deviceId}` | `broker.write` | — | حذف دستگاه |
| `irnoti.push().contact_lookup("id", json!({…})).await` | `GET /sdk-apps/{id}/contacts` | `broker.write` | — | جست‌وجوی مخاطب برای اتصال |
| `irnoti.push().device_link("id", "deviceId", json!({…})).await` | `PUT /sdk-apps/{id}/devices/{deviceId}/contact` | `broker.write` | — | اتصال دستگاه به مخاطب |
| `irnoti.push().device_unlink("id", "deviceId").await` | `DELETE /sdk-apps/{id}/devices/{deviceId}/contact` | `broker.write` | — | جدا کردن دستگاه از مخاطب |
| `irnoti.push().send("id", json!({…})).await` | `POST /sdk-apps/{id}/send` | `broker.write` | — | ارسال پوش |
| `irnoti.push().cancel_message("id", "messageId").await` | `POST /sdk-apps/{id}/messages/{messageId}/cancel` | `broker.write` | — | لغو پوش زمان‌بندی‌شده |
| `irnoti.push().list_messages("id", json!({…})).await` | `GET /sdk-apps/{id}/messages` | `broker.read` | — | پوش‌های ارسالی |
| `irnoti.push().message_stats("id", "messageId").await` | `GET /sdk-apps/{id}/messages/{messageId}/stats` | `broker.read` | — | آمار یک پوش |
| `irnoti.push().messages_csv("id").await` | `GET /sdk-apps/{id}/messages/export.csv` | `broker.read` | — | خروجی CSV پوش‌ها |
| `irnoti.push().analytics("id", json!({…})).await` | `GET /sdk-apps/{id}/analytics` | `broker.read` | — | تحلیل اپ |
| `irnoti.push().insights("id", json!({…})).await` | `GET /sdk-apps/{id}/insights` | `broker.read` | — | بینش رفتار کاربران |
| `irnoti.push().transports("id").await` | `GET /sdk-apps/{id}/transports` | `broker.read` | — | وضعیت کانال‌های ارسال |
| `irnoti.push().set_apns("id", json!({…})).await` | `PUT /sdk-apps/{id}/apns` | `broker.write` | — | تنظیم APNs مستقیم |
| `irnoti.push().delete_apns("id").await` | `DELETE /sdk-apps/{id}/apns` | `broker.write` | — | حذف APNs |
| `irnoti.push().set_webpush("id", json!({…})).await` | `POST /sdk-apps/{id}/webpush` | `broker.write` | — | فعال‌سازی وب‌پوش |
| `irnoti.push().delete_webpush("id").await` | `DELETE /sdk-apps/{id}/webpush` | `broker.write` | — | حذف وب‌پوش |
| `irnoti.push().list_automations("id").await` | `GET /sdk-apps/{id}/automations` | `broker.read` | — | اتوماسیون‌های پوش |
| `irnoti.push().create_automation("id", json!({…})).await` | `POST /sdk-apps/{id}/automations` | `broker.write` | — | ساخت اتوماسیون پوش |
| `irnoti.push().update_automation("id", "aid", json!({…})).await` | `PATCH /sdk-apps/{id}/automations/{aid}` | `broker.write` | — | ویرایش اتوماسیون |
| `irnoti.push().delete_automation("id", "aid").await` | `DELETE /sdk-apps/{id}/automations/{aid}` | `broker.write` | — | حذف اتوماسیون |
| `irnoti.push().automation_runs("id", "aid").await` | `GET /sdk-apps/{id}/automations/{aid}/runs` | `broker.read` | — | اجراهای اتوماسیون |
| `irnoti.push().list_forms("id").await` | `GET /sdk-apps/{id}/forms` | `broker.read` | — | فرم‌های اپ |
| `irnoti.push().create_form("id", json!({…})).await` | `POST /sdk-apps/{id}/forms` | `broker.write` | — | ساخت فرم |
| `irnoti.push().update_form("id", "fid", json!({…})).await` | `PATCH /sdk-apps/{id}/forms/{fid}` | `broker.write` | — | ویرایش فرم |
| `irnoti.push().delete_form("id", "fid").await` | `DELETE /sdk-apps/{id}/forms/{fid}` | `broker.write` | — | حذف فرم |
| `irnoti.push().form_stats("id", "fid", json!({…})).await` | `GET /sdk-apps/{id}/forms/{fid}/stats` | `broker.read` | — | آمار فرم |
| `irnoti.push().list_feeds("id").await` | `GET /sdk-apps/{id}/feeds` | `broker.read` | — | فیدهای خودکار |
| `irnoti.push().create_feed("id", json!({…})).await` | `POST /sdk-apps/{id}/feeds` | `broker.write` | — | ساخت فید |
| `irnoti.push().update_feed("id", "fid", json!({…})).await` | `PATCH /sdk-apps/{id}/feeds/{fid}` | `broker.write` | — | ویرایش فید |
| `irnoti.push().delete_feed("id", "fid").await` | `DELETE /sdk-apps/{id}/feeds/{fid}` | `broker.write` | — | حذف فید |
| `irnoti.push().check_feed("id", "fid").await` | `POST /sdk-apps/{id}/feeds/{fid}/check` | `broker.write` | — | بررسی فوری فید |

## voipRouting

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_routing().list_routes().await` | `GET /voip/routes` | `sms.read` | — | مسیر تماس شماره‌ها |
| `irnoti.voip_routing().put_route("numberId", json!({…})).await` | `PUT /voip/routes/{numberId}` | `sms.send` | — | تنظیم مسیر یک شماره |
| `irnoti.voip_routing().delete_route("numberId").await` | `DELETE /voip/routes/{numberId}` | `sms.send` | — | حذف مسیر شماره |
| `irnoti.voip_routing().route_preview("numberId", json!({…})).await` | `GET /voip/routes/{numberId}/preview` | `sms.read` | — | پیش‌نمایش مسیر در یک زمان |
| `irnoti.voip_routing().list_groups().await` | `GET /voip/groups` | `sms.read` | — | گروه‌های زنگ |
| `irnoti.voip_routing().create_group(json!({…})).await` | `POST /voip/groups` | `sms.send` | — | ساخت گروه زنگ |
| `irnoti.voip_routing().update_group("id", json!({…})).await` | `PUT /voip/groups/{id}` | `sms.send` | — | ویرایش گروه زنگ |
| `irnoti.voip_routing().delete_group("id").await` | `DELETE /voip/groups/{id}` | `sms.send` | — | حذف گروه زنگ |
| `irnoti.voip_routing().list_ivrs().await` | `GET /voip/ivrs` | `sms.read` | — | منوهای صوتی (IVR) |
| `irnoti.voip_routing().create_ivr(json!({…})).await` | `POST /voip/ivrs` | `sms.send` | — | ساخت IVR |
| `irnoti.voip_routing().update_ivr("id", json!({…})).await` | `PUT /voip/ivrs/{id}` | `sms.send` | — | ویرایش IVR |
| `irnoti.voip_routing().delete_ivr("id").await` | `DELETE /voip/ivrs/{id}` | `sms.send` | — | حذف IVR |
| `irnoti.voip_routing().list_time_conditions().await` | `GET /voip/time-conditions` | `sms.read` | — | شرط‌های زمانی |
| `irnoti.voip_routing().create_time_condition(json!({…})).await` | `POST /voip/time-conditions` | `sms.send` | — | ساخت شرط زمانی |
| `irnoti.voip_routing().update_time_condition("id", json!({…})).await` | `PUT /voip/time-conditions/{id}` | `sms.send` | — | ویرایش شرط زمانی |
| `irnoti.voip_routing().delete_time_condition("id").await` | `DELETE /voip/time-conditions/{id}` | `sms.send` | — | حذف شرط زمانی |
| `irnoti.voip_routing().list_extensions().await` | `GET /voip/extensions` | `sms.read` | — | شماره‌های داخلی |
| `irnoti.voip_routing().create_extension(json!({…})).await` | `POST /voip/extensions` | `sms.send` | — | ساخت داخلی |
| `irnoti.voip_routing().update_extension("id", json!({…})).await` | `PUT /voip/extensions/{id}` | `sms.send` | — | ویرایش داخلی |
| `irnoti.voip_routing().delete_extension("id").await` | `DELETE /voip/extensions/{id}` | `sms.send` | — | حذف داخلی |

## voipSip

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_sip().list().await` | `GET /voip/sip-accounts` | `sms.read` | — | حساب‌های SIP |
| `irnoti.voip_sip().create(json!({…})).await` | `POST /voip/sip-accounts` | `sms.send` | — | ساخت حساب SIP |
| `irnoti.voip_sip().update("id", json!({…})).await` | `PATCH /voip/sip-accounts/{id}` | `sms.send` | — | تغییر داخلیِ حساب |
| `irnoti.voip_sip().config("id").await` | `GET /voip/sip-accounts/{id}/config` | `sms.read` | — | تنظیمات اتصال سافت‌فون |
| `irnoti.voip_sip().credentials("id").await` | `POST /voip/sip-accounts/{id}/credentials` | `sms.send` | — | دریافت اطلاعات ورود |
| `irnoti.voip_sip().sync("id").await` | `POST /voip/sip-accounts/{id}/sync` | `sms.send` | — | همگام‌سازی با مرکز تلفن |
| `irnoti.voip_sip().rotate("id").await` | `POST /voip/sip-accounts/{id}/rotate` | `sms.send` | — | چرخش رمز |
| `irnoti.voip_sip().delete("id").await` | `DELETE /voip/sip-accounts/{id}` | `sms.send` | — | حذف حساب SIP |
| `irnoti.voip_sip().settings("id", json!({…})).await` | `PUT /voip/sip-accounts/{id}/settings` | `sms.send` | — | تنظیم حساب SIP |

## voipLive

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_live().hangup("id").await` | `POST /voip/calls/{id}/hangup` | `sms.send` | — | قطع تماس |
| `irnoti.voip_live().hold("id", json!({…})).await` | `POST /voip/calls/{id}/hold` | `sms.send` | — | نگه‌داشتن تماس |
| `irnoti.voip_live().transfer("id", json!({…})).await` | `POST /voip/calls/{id}/transfer` | `sms.send` | — | انتقال تماس |
| `irnoti.voip_live().spy("id", json!({…})).await` | `POST /voip/calls/{id}/spy` | `sms.send` | — | شنود سرپرست |
| `irnoti.voip_live().list_conferences().await` | `GET /voip/conferences` | `sms.read` | — | کنفرانس‌ها |
| `irnoti.voip_live().create_conference(json!({…})).await` | `POST /voip/conferences` | `sms.send` | — | ساخت کنفرانس |
| `irnoti.voip_live().add_participant("id", json!({…})).await` | `POST /voip/conferences/{id}/participants` | `sms.send` | — | افزودن شرکت‌کننده |
| `irnoti.voip_live().end_conference("id").await` | `POST /voip/conferences/{id}/end` | `sms.send` | — | پایان کنفرانس |

## voipCampaign

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_campaign().list().await` | `GET /voip/campaigns` | `sms.read` | — | کمپین‌های تماس |
| `irnoti.voip_campaign().create(json!({…})).await` | `POST /voip/campaigns` | `sms.send` | — | ساخت کمپین تماس |
| `irnoti.voip_campaign().get("id").await` | `GET /voip/campaigns/{id}` | `sms.read` | — | جزئیات کمپین |
| `irnoti.voip_campaign().targets("id", json!({…})).await` | `GET /voip/campaigns/{id}/targets` | `sms.read` | — | مخاطبان کمپین |
| `irnoti.voip_campaign().results("id").await` | `GET /voip/campaigns/{id}/results` | `sms.read` | — | نتایج کمپین |
| `irnoti.voip_campaign().start("id").await` | `POST /voip/campaigns/{id}/start` | `sms.send` | — | شروع کمپین |
| `irnoti.voip_campaign().pause("id").await` | `POST /voip/campaigns/{id}/pause` | `sms.send` | — | توقف کمپین |
| `irnoti.voip_campaign().cancel("id").await` | `POST /voip/campaigns/{id}/cancel` | `sms.send` | — | لغو کمپین |
| `irnoti.voip_campaign().create_voice_confirm(json!({…})).await` | `POST /voice-confirm` | `sms.send` | — | تأیید تلفنی |
| `irnoti.voip_campaign().list_voice_confirm().await` | `GET /voice-confirm` | `sms.read` | — | فهرست تأییدهای تلفنی |
| `irnoti.voip_campaign().get_voice_confirm("id").await` | `GET /voice-confirm/{id}` | `sms.read` | — | نتیجهٔ تأیید تلفنی |
| `irnoti.voip_campaign().otp_voices().await` | `GET /voip/otp-voices` | `sms.read` | — | صداهای کد تأیید صوتی |

## voipRecords

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_records().list(json!({…})).await` | `GET /voip/recordings` | `sms.read` | — | ضبط‌ها و پیام‌های صوتی |
| `irnoti.voip_records().get("id").await` | `GET /voip/recordings/{id}` | `sms.read` | — | جزئیات ضبط |
| `irnoti.voip_records().link("id").await` | `POST /voip/recordings/{id}/link` | `sms.read` | — | لینک موقت شنیدن |
| `irnoti.voip_records().transcribe("id").await` | `POST /voip/recordings/{id}/transcribe` | `sms.send` | — | رونویسی ضبط |
| `irnoti.voip_records().delete("id").await` | `DELETE /voip/recordings/{id}` | `sms.send` | — | حذف ضبط |

## voipReports

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_reports().summary(json!({…})).await` | `GET /voip/reports/summary` | `sms.read` | — | خلاصهٔ تماس‌ها |
| `irnoti.voip_reports().calls(json!({…})).await` | `GET /voip/reports/calls` | `sms.read` | — | گزارش تماس‌ها |
| `irnoti.voip_reports().csv(json!({…})).await` | `GET /voip/reports/calls.csv` | `sms.read` | — | خروجی CSV تماس‌ها |
| `irnoti.voip_reports().list_block().await` | `GET /voip/blocklist` | `sms.read` | — | فهرست مسدودی |
| `irnoti.voip_reports().add_block(json!({…})).await` | `POST /voip/blocklist` | `sms.send` | — | مسدود کردن شماره |
| `irnoti.voip_reports().remove_block("id").await` | `DELETE /voip/blocklist/{id}` | `sms.send` | — | رفع مسدودی |
| `irnoti.voip_reports().pricing_mine().await` | `GET /voip/pricing` | `sms.read` | — | تعرفهٔ VoIP حساب من |

## voipFlow

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_flow().list().await` | `GET /voip/flows` | `sms.read` | — | بوم‌های مسیر تماس |
| `irnoti.voip_flow().get("numberId").await` | `GET /voip/flows/{numberId}` | `sms.read` | — | بوم یک شماره |
| `irnoti.voip_flow().save("numberId", json!({…})).await` | `PUT /voip/flows/{numberId}` | `sms.send` | — | ذخیرهٔ پیش‌نویس بوم |
| `irnoti.voip_flow().delete("numberId").await` | `DELETE /voip/flows/{numberId}` | `sms.send` | — | حذف بوم |
| `irnoti.voip_flow().publish("numberId", json!({…})).await` | `POST /voip/flows/{numberId}/publish` | `sms.send` | — | انتشار بوم |
| `irnoti.voip_flow().unpublish("numberId").await` | `POST /voip/flows/{numberId}/unpublish` | `sms.send` | — | لغو انتشار |
| `irnoti.voip_flow().import("numberId").await` | `POST /voip/flows/{numberId}/import` | `sms.send` | — | درون‌ریزی مسیر موجود به بوم |
| `irnoti.voip_flow().simulate("numberId", json!({…})).await` | `POST /voip/flows/{numberId}/simulate` | `sms.read` | — | شبیه‌سازی تماس روی بوم |
| `irnoti.voip_flow().check(json!({…})).await` | `POST /voip/flows/check` | `sms.read` | — | اعتبارسنجی نمودار |
| `irnoti.voip_flow().layout(json!({…})).await` | `POST /voip/flows/layout` | `sms.read` | — | چیدمان خودکار نمودار |
| `irnoti.voip_flow().ai(json!({…})).await` | `POST /voip/flows/ai/draft` | `sms.send` | — | پیش‌نویس هوشمند بوم |

## voipNotify

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_notify().list_secrets().await` | `GET /voip/notify/secrets` | `sms.read` | — | رمزهای امضای وب‌هوک |
| `irnoti.voip_notify().create_secret(json!({…})).await` | `POST /voip/notify/secrets` | `sms.send` | — | ساخت رمز امضا |
| `irnoti.voip_notify().delete_secret("id").await` | `DELETE /voip/notify/secrets/{id}` | `sms.send` | — | حذف رمز امضا |
| `irnoti.voip_notify().notify_jobs().await` | `GET /voip/notify/jobs` | `sms.read` | — | اعلان‌های اخیر |
| `irnoti.voip_notify().list_dial_actions().await` | `GET /voip/dial-actions` | `sms.read` | — | کدهای شماره‌گیری |
| `irnoti.voip_notify().create_dial_action(json!({…})).await` | `POST /voip/dial-actions` | `sms.send` | — | ساخت کد شماره‌گیری |
| `irnoti.voip_notify().update_dial_action("id", json!({…})).await` | `PUT /voip/dial-actions/{id}` | `sms.send` | — | ویرایش کد شماره‌گیری |
| `irnoti.voip_notify().delete_dial_action("id").await` | `DELETE /voip/dial-actions/{id}` | `sms.send` | — | حذف کد شماره‌گیری |

## voipWorkspaces

| Call | HTTP | Scope | Sandbox | What it does |
|---|---|---|---|---|
| `irnoti.voip_workspaces().list().await` | `GET /voip/workspaces` | `sms.read` | — | فهرست پروژه‌های VoIP |
| `irnoti.voip_workspaces().create(json!({…})).await` | `POST /voip/workspaces` | `sms.send` | — | ساخت پروژهٔ VoIP |
| `irnoti.voip_workspaces().get("id").await` | `GET /voip/workspaces/{id}` | `sms.read` | — | جزئیات پروژهٔ VoIP |
| `irnoti.voip_workspaces().rename("id", json!({…})).await` | `PATCH /voip/workspaces/{id}` | `sms.send` | — | تغییر نام پروژهٔ VoIP |
| `irnoti.voip_workspaces().delete("id").await` | `DELETE /voip/workspaces/{id}` | `sms.send` | — | حذف پروژهٔ VoIP |
| `irnoti.voip_workspaces().rotate_agent("id").await` | `POST /voip/workspaces/{id}/agent/rotate` | `sms.send` | — | چرخش توکن عامل سانترال |
| `irnoti.voip_workspaces().get_server("id").await` | `GET /voip/workspaces/{id}/server` | `sms.read` | — | خواندن تنظیم سرور |
| `irnoti.voip_workspaces().put_server("id", json!({…})).await` | `PUT /voip/workspaces/{id}/server` | `sms.send` | — | ذخیرهٔ تنظیم سرور |
| `irnoti.voip_workspaces().attach_number("id", json!({…})).await` | `POST /voip/workspaces/{id}/numbers` | `sms.send` | — | اتصال شمارهٔ خریداری‌شده |
| `irnoti.voip_workspaces().detach_number("id", "numberId").await` | `DELETE /voip/workspaces/{id}/numbers/{numberId}` | `sms.send` | — | جدا کردن شماره از پروژه |
| `irnoti.voip_workspaces().register_own_numbers("id", json!({…})).await` | `POST /voip/workspaces/{id}/own-numbers` | `sms.send` | — | ثبت شماره‌های خودتان |
| `irnoti.voip_workspaces().create_trunk("id", json!({…})).await` | `POST /voip/workspaces/{id}/trunks` | `sms.send` | — | ساخت ترانک سفارشی |
| `irnoti.voip_workspaces().trunk_platform("id", json!({…})).await` | `POST /voip/workspaces/{id}/trunks/platform` | `sms.send` | — | ساخت ترانک روی شمارهٔ ما |
| `irnoti.voip_workspaces().update_trunk("id", "trunkId", json!({…})).await` | `PUT /voip/workspaces/{id}/trunks/{trunkId}` | `sms.send` | — | ویرایش ترانک |
| `irnoti.voip_workspaces().login_trunk("id", "trunkId").await` | `POST /voip/workspaces/{id}/trunks/{trunkId}/login` | `sms.send` | — | ورود ترانک |
| `irnoti.voip_workspaces().sync_trunk("id", "trunkId").await` | `POST /voip/workspaces/{id}/trunks/{trunkId}/sync` | `sms.send` | — | همگام‌سازی ترانک |
| `irnoti.voip_workspaces().check_trunk("id").await` | `POST /voip/workspaces/{id}/trunks/check` | `sms.read` | — | بررسی وضعیت ترانک‌ها |
| `irnoti.voip_workspaces().delete_trunk("id", "trunkId").await` | `DELETE /voip/workspaces/{id}/trunks/{trunkId}` | `sms.send` | — | حذف ترانک |
