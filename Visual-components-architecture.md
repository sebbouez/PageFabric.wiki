This page describes the architecture of common visual components used in PageFabric pages.

## Box

A **Box** is a section that can contain one or more components.

**HTML Structure**

    <section class="pfBox">
    ...BOX CONTENT...
    </section>

**Styling**

When you select a style property to apply to a Box, a CSS classname will be added to the root `section` of class `pfBox`.
For example, when you select the **Primary Color Background** style, the tag will be transformed like that:

    <section class="pfBox background-primary"></section>


## Card

A **Card** is a section that is supposed to be used inside de **Cards Container**. Its layout is based on **Flex** CSS feature. It can contain one or more children.

**HTML Structure**

    <section class="pfCard">
      <div class="cardPlaceholder">
        <div class="cardContent cardFill">
          ...CARD CONTENT...
        </div>
      </div>
    </section>

**Styling**

When you select a style property to apply to a **Card**, a CSS classname will be added to the root `section` of class `pfCard`.
For example, when you select the **Primary Color Background** style, the tag will be transformed like that:

    <section class="pfCard background-primary">...

Note that the **Card** doesn't work like the **Box** when applying styles. Styles are not appylied directly to the **Card** `section` itself, they are applyied to its children:

* The `cardPlaceholder` will support the padding
* The `cardFill` will support the filling color
* The `cardContent` will support additional padding depending on user's choice

This order of children may change depending on the desired visual result. For example, when you add a **Card** with an image on top and text on bottom, you want the padding to be applyied only on the lower part, so the image will be outside of the `cardContent` div.

## Text container

A **Text container** part is a component that will contain text only.

**HTML Structure**

    <article>
    ...TEXT CONTENT...
    </article>

**Styling**

When you select a style property to apply to a **Text container**, a CSS classname will be added to the root `article`.
For example, when you select the **Primary Color Foreground** style, the tag will be transformed like that:

    <article class="text-primary">...

**User features**

The typing experience in a **Text container** is similar to text editing in Word. When text selection changes, a mini toolbar appears, the text format options are enabled (bold, italic, alignment...). It is possible to change heading level, and apply WordArt style (H1 with CSS3).