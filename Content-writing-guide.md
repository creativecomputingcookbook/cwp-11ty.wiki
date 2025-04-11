See [here](https://github.com/creativecomputingcookbook/cwp-11ty/blob/4738429bb4144fc911816be544f897985b961933/src/foundations/servo.md) for a minimal example. Switch to "Code" view (or download) to get the markdown code.

Please clone or download the repository and edit locally; don't edit directly on GitHub.

## Where to create

The current setup is that there are 2 categories, builds and foundations; each page needs to belong to either one. (It is possible for me to specify more categories as needed.) You can see the categories in the `src` directory.

## File name

Lower-cased version of the title with spaces replaced with hi-fens. It could be shortened while remaining readable.

## Front matter

At the front of each markdown file is the [front matter](https://www.11ty.dev/docs/data-frontmatter/).

```markdown
---
title: 'Servo Motor'
tags: ['test2', 'test3']
related: ['Corporate in Red']
thumbnail: '/images/servo.png'
meta:
  desc:
    "A servo motor is like a tiny robot motor that can turn to a specific position. Here's how you can program it in Arduino!"
---
```

### How to specify an "array"

* Empty array: `[]`
* Array with one item: `['Item']`
* Array with two items: `['Item 1', 'Item 2']`

so on so forth.

### `title`

Title of the page, in proper casing. This will be displayed on the top of the page.

### `tags`

An array of tags. Each tag should be in proper casing. Note that `Builds` and `Foundations` tags are implied from the directory and thus should not be specified again. This is used for the filters on the home page.

### `related`

An array of `title`s of related pages, which is displayed at the bottom. This can be empty. Note that each item must exactly match the `title` property of the front matter of the pages you want to link to.

### `thumbnail`

A path to an image. This is displayed under the title in the page, and as part of the page's card item on other pages (home, "related pages" section, etc.) This can be either:

* A path relative to `/src/` if you choose to upload the image onto the repository, or
* Any arbitrary URL that links to an image, as long as it is accessible to the public (put your URL in your browser's incognito mode to check).

### `meta`

`desc` can just be a one-line summary of the page. It is not displayed on the page itself, instead it will be shown when someone shares the page on social media. This is optional.

## Content

Use Markdown wherever possible. Also see the [Markdown Reference](https://commonmark.org/help/). You can also experiment with the text in Slack or Discord.

Some components that I have specified are:

### Collapsible

```html
<collapsible title="Collapsible title (Markdown not allowed)">
Collapsible content (Markdown allowed)
</collapsible>
```

### Step

A simple two-column component intended to illustrate a step in a procedure.

If you want image on the left side (see [thumbnail](#thumbnail) for information on image path):

```html
<step img="Path to image">
Text for the right side (Markdown allowed)
</step>
```

If you want text on the left side instead:

```html
<step>
<div slot="left">Text for the left side (Markdown allowed)</div>
Text for the right side (Markdown allowed)
</step>
```

### Inline code

Same as most Markdown setups:

    `inline code`

Looks like `inline code`.

There is no highlighting. Use that if you want to refer to a variable or a line of code inside standard text.

### Code blocks

In most Markdown setups (like Discord) you can specify a language in a code block, like this:

    ```arduino
    #include "arduino/Arduino.h"
    
    int main(){
      init(); //Don't forget this!
      pinMode(13,OUTPUT);
      while(1) {
        digitalWrite(13,HIGH);
        delay(50);
        digitalWrite(13,LOW);
        delay(1700);
      }
    }
    ```

and the code will be highlighted as Arduino code, as specified on top.

There are some extra options here:

* If a forward slash is added after the specified language (eg. `arduino/`), then line numbers will be added before each line.
* If some range of line numbers is added after the slash (eg. `arduino/5-10`), then on top of the line numbers, the specified lines will be highlighted in yellow.

**Updated April 11:** if the code contains any statement that contains angle brackets (like `import <Servo.h>`) then you must use

```html
<syntax-highlight language="arduino">
code here...
</syntax-highlight>
```

The extra options above can be specified in the `language` property.

## Upload your changes

If you are familiar with Git, try to group your recent changes in one commit.

If you are not familiar with Git, you should learn (it is pretty much a prerequisite for any serious computer science work :) you can play with [Oh My Git!](https://blinry.itch.io/oh-my-git), I've heard it's a good intro to Git)... Jokes aside, here's what you can do:

* Navigate to either the `builds` or `foundations` folder;
* Add file => Upload files;
* Drag all your new & edited markdown files *in that specific folder* into the box;
* Describe your changes and commit.

## Check

Wait a few minutes, then go to https://creativecomputingcookbook.github.io/cwp-11ty/. Your page should be in the prescribed category.

Don't hesitate to talk to me if anything is not working as expected, I can point you to the right direction.