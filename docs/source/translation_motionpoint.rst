===============================
Motionpoint
===============================

Ignore for translation in content
====================================

In content, we sometimes have strings that we do not want to have Motionpoint change. The most common use case is in Easy Forms where we want the English title to appear next to the translated Spanish title.

To tell Motionpoint to ignore text and render as is:

* Highlight the text you want Motionpoint to ignore
* In the styles dropdown, select Spanish

  * The text will display in the WYSIWYG with a light blue background
  * The text will not display on the front-end of the English site
  * The text will appear **as is** on the Spanish site.
  * Will be replaced with the appropriate Motionpoint Directive Tags (DT). See below for the resulting HTML that will be shown in the "View source" in the browser on the front-end.

.. image:: ../assets/spanish-markup.png

When rendered on the front end, the <span class="Spanish"> tags will be replaced with the correct Motionpoint DT tags.

.. code:: html

   <!-- mp_trans_disable_start -->
   <!-- mp_trans_add
     <span>The text you want ignored</span> -->
    <!-- mp_trans_disable_end --> “
    
.. note:: This can be used for both English and Spanish text; the text will not be translated and will display on the Spanish site as-is.

Removing, adding, and translating via Motionpoint Directive Tags
====================================================================

Images
===========

Images with text that must be translated have two options:

* If they are expected to change regularly (such as screenshots), these should be done in CKeditor using appropriate tagging.
* If they are expected to be static, ask Yaima to create a ticket with Motionpoint to translate the images.

Javascript
============

Text that resides in a Javascript file, such as placeholders, can not be directly translated by Motionpoint. These will not appear available in LiveEdit. Ask Yaima to create a ticket with Motionpoint to translate.

Dynamic Text
==============
Dynamic text, such as those in forms in Get Legal Help, or that can't be easily crawled by Motionpoint, such as user-specific summary pages on Debt Help Illinois require extra work.

To expose to Motionpoint:
* Copy and paste the HTML into a basic page
* Open the basic page so Motionpoint picks it up
* This should allow Motionpoint to translate the segments and pick them back up on dynamic pages.

.. note:: If after 48 hours, the translations are still not there, ask Yaima to open a ticket with Motionpoint to translate the basic page.


In Code
==========

To remove an element from appearing on Spanish, it should be wrapped in the remove directive.
.. code:: html
   <!-- mp_trans_remove_start -->
        HTML to remove
   <!-- mp_trans_remove_end -->

To add an element to display on Spanish only, and not be translated, wrap it in a disable directive and translation add directive.

.. code:: html
   <!-- mp_trans_disable_start -->
   <!-- mp_trans_add    
       HTML to add but not translate
    -->
   <!-- mp_trans_disable_end -->

To add an element to display on Spanish only, and expose it for translation, wrap it in the translation add directive.

.. code:: html
   <!-- mp_trans_add    
       HTML to add but not translate
    -->


Controlling Block Visibility by Language (Motionpoint)
========================================================

.. warning:: This can be sketchy in how it works.

Some blocks should only appear on the English site, and others only on the Spanish site. You can now control this directly in the block layout UI — no developer needed.

How it works
--------------

When a visitor lands on the Spanish site, their traffic is routed through Motionpoint's servers. The new Motionpoint visibility condition detects this and shows or hides a block accordingly.

Setting visibility on a block
-------------------------------

1. Go to **Structure > Block layout** and find the block you want to configure, or place a new block.
2. Click **Configure** on the block.
3. Scroll down to the **Visibility** section and expand it.
4. Click **Motionpoint** to expand the condition.
5. Choose your setting:
   - **Show on Spanish site only** — the block will only appear when traffic comes through Motionpoint (i.e., the Spanish site).
   - **Show on English site only** — the block will be hidden when traffic comes through Motionpoint.
   - **Show on all pages** (default) — no Motionpoint filtering; the block appears everywhere.
6. Save the block configuration.

Common use cases
------------------

**Showing a Spanish-only block** (e.g., a Spanish-language search widget or banner): place the block and set visibility to "Show on Spanish site only."

**Hiding an English-only block from Spanish** (e.g., Ask ILAO search, which has a separate Spanish equivalent): find the block and set visibility to "Show on English site only."

.. note::
    - This condition works alongside other visibility conditions (e.g., pages, roles). All conditions must be met for the block to display.
    - For more complex cases — such as views or components that need language-specific behavior — contact Gwen or Mike, as those require developer implementation.
    - Do not use native Drupal language conditions for Motionpoint-related visibility; use this condition instead.
    

