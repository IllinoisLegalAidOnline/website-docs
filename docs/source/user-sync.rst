=====================================
Mailchimp subscriber sync
=====================================

.. contents:: On this page
   :local:
   :depth: 2

Overview
========

ILAO website users are added to and updated in Mailchimp by the custom
``ilao_mailchimp`` module. There are two ways a person reaches the ILAO
Mailchimp audience from the website:

#. **Website accounts.** Every time a user account is saved, the site pushes
   that user's name, address, role and newsletter choices to Mailchimp.
#. **Public sign-up forms.** Anyone, with or without an account, can sign up
   for the eNewsletter through a stand-alone form.

All website subscribers go into the Master audience. Roles and
newsletter choices are stored as Mailchimp **groups** (interests) in that
audience, not as separate audiences.

.. note:: self-registration the visitor is anonymous, so the new account is **not** sent
to Mailchimp when it is created. The first sync usually happens when the user follows
the verification link and saves their password, or the next time anyone saves
the account. A user who never completes that step never reaches Mailchimp, which is okay.
