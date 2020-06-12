This article describes the XML file that must be created to add custom **Box decoration** in the **Styles and layout** panel.  
Files are named `*.pfdecoration`

The files are stored in this folder:
`C:\Users\_user_\AppData\Local\PageFabric\CustomItems`


**Root Node**

The root node is a `pf:BoxDecoration`:

    <pf:BoxDecoration xmlns:pf="http://schemas.getpagefabric.com/2020/boxDecorationDefinition">

The root node must contain these nodes:

* `pf:Author` Contains the name of the author
* `pf:CssClassName` Is the CSS classname that will be applied to the parent HTML node when the user selects this decoration
* `pf:Resources` Contains the list of textual resources in different languages
    * `pf:Resource` Is a set of textual resources for one language
        * `pf:Title` Is the Title of the Box decoration in a certain language
        * `pf:Description` Is the description of the Box in a certain language
* `pf:CssContent` The CSS rules that define this Box decoration

## Example
This example will create a new Box Decoration.  
It's name is variable depending on the user's system language.  
If the user if French, he will see "Décoration de boite 1" in his combobox. If he is English, he will see "Box decoration sample 1".  
When the user selects this Box Decoration, the CSS class `pfSamplesBoxDecoration1` will be added to the selected `section.pfBox`. (See [Visual Components Architecture](../Visual-components-architecture/))

      <?xml version="1.0" encoding="utf-8" ?>

      <pf:BoxDecoration xmlns:pf="http://schemas.getpagefabric.com/2020/boxDecorationDefinition">
  
        <pf:Author>PageFabric Samples</pf:Author>
        <!-- The CSS classname to add to the root component -->
        <pf:CssClassName>pfSamplesBoxDecoration1</pf:CssClassName>

        <pf:Resources>
          <pf:Resource lang="fr">
            <pf:Title>Décoration de boite 1</pf:Title>
            <pf:Description>Une description</pf:Description>
          </pf:Resource>
  
          <pf:Resource lang="en">
            <pf:Title>Box decoration sample 1</pf:Title>
            <pf:Description>A text description</pf:Description>
          </pf:Resource>
        </pf:Resources>
  
        <pf:CssContent>
          <![CDATA[
          .pfSamplesBoxDecoration1
          {
            border:2px solid red;
          }
          ]]>
        </pf:CssContent>
  
      </pf:BoxDecoration>

## Warning

Note that Box Decoration can apply to **Boxes** and **Cards**.  
It means that you must be careful when you create your CSS rules.  
Let's say you create this rule

    .myRule { background:red; }

It will apply to the whole component. In the case of **Card** the result won't be as good as expected because the **Card** as a security inner Padding (due to Flex floating). So you should better write this:

    .pfBox.myRule { background:red; }
    .pfCard.myRule .cardFill { background:red; }

This way, your Red background will apply properly in **Boxes** AND **Cards**. (See [Visual Components Architecture](../Visual-components-architecture/))