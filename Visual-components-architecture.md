This page describes the architecture of common visual components used in PageFabric pages.

## Box

A box is a section that can contain one or more components.

**HTML Structure**
`<section class="pfBox">
...BOX CONTENT...
</section>`

When you select a style property to apply to a box, a CSS classname will be added to the root `section`.
For example, when you select the **Primary Color Background** style, the tag will be transformed like that:

`<section class="pfBox background-primary"></section>`


## Card

A card is a section that is supposed to be used inside de **Cards Container**. Its layout is based on **Flex** CSS feature. 

**HTML Structure**
`<section class="pfCard padding-10 background-neutralLighter">`
  `<div class="cardPlaceholder">`
    `<div class="cardContent cardFill">`
    `...CARD CONTENT...`
    `</div>`
  `</div>`
`</section>`
