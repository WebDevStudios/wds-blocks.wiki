# Global Components
Below you will find a list of the custom Components included with WDS Gutenberg. Here you will find details on how these Components are built, what they do, and how to add them to your [[Blocks]].

***

## Background Options
![](https://dl.dropbox.com/s/r47j1bo59doffe0/Screenshot%202018-04-24%2012.15.50.jpg?dl=0)

A component to allow for the setting of a Background Image, Background Color, or Background Video.

### Usage

First, import the `InspectorControls` block from core Gutenberg.
``` javascript
const {
	InspectorControls,
} = wp.blocks;
```

This is added to a block by first importing the `BackgroundOptions` functions.
``` javascript
import BackgroundOptions, { BackgroundOptionsAttributes, BackgroundOptionsClasses, BackgroundOptionsInlineStyles, BackgroundOptionsVideoOutput } from '../../components/background-options';
```

Next, the `attributes` for the Background Options need to be included in your Block. Below, we are using the Default Block as an example.
``` javascript
attributes: {
    message: {
        type: 'array',
        source: 'children',
        selector: '.content-block',
    },
    ...BackgroundOptionsAttributes,
},
```

In the `edit` function of your block, include the `InspectorControls` panel and our imported `BackgroundOptions` component.
``` javascript
!! props.focus && (
    <InspectorControls key="inspector">
        { BackgroundOptions( props ) }
    </InspectorControls>
),
```

Finally, display the `BackgroundOptions` classes and inline styles as seen below. Again, this example utilizes the Default Block. This needs to be added in both the `edit` and `save` functions.
``` javascript
<section
    key="editable-content-example-block-with-options"
    className={ classnames(
        props.className,
        ...BackgroundOptionsClasses( props ),
    ) }
    style={ {
        ...BackgroundOptionsInlineStyles( props ),
    } }
>

    { BackgroundOptionsVideoOutput( props ) }
```

Now you are able to see the Background Options panel and add an image, video, or color as a background element.

## Text Options
![](https://dl.dropbox.com/s/nfj5xm3m3l7jltb/Screenshot%202018-04-24%2012.16.20.jpg?dl=0)

A component to allow for the setting of a Text Color in a block.

### Usage

First, import the `InspectorControls` block from core Gutenberg.
``` javascript
const {
	InspectorControls,
} = wp.blocks;
```

This is added to a block by first importing the `TextOptions` functions.
``` javascript
import TextOptions, { TextOptionsAttributes, TextOptionsInlineStyles } from '../../components/text-options';
```

Next, the `attributes` for the Text Options need to be included in your Block. Below, we are using the Default Block as an example.
``` javascript
attributes: {
    message: {
        type: 'array',
        source: 'children',
        selector: '.content-block',
    },
    ...TextOptionsAttributes,
},
```

In the `edit` function of your block, include the `InspectorControls` panel and our imported `TextOptions` component.
``` javascript
!! props.focus && (
    <InspectorControls key="inspector">
        { TextOptions( props ) }
    </InspectorControls>
),
```

Finally, display the `TextOptions` classes and inline styles as seen below. Again, this example utilizes the Default Block. This needs to be added in both the `edit` and `save` functions.
``` javascript
<section
    key="editable-content-example-block-with-options"
    className={ classnames(
        props.className,
    ) }
    style={ {
        ...TextOptionsInlineStyles( props ),
    } }
>
```

Because heading styles are overridden in the dashboard, we are also adding inline styles to the Block's `h2` only in the `edit` function.
``` javascript
<header className="content-block-header">
    <h2
        style={ {
            color: props.attributes.textColor ? props.attributes.textColor : null,
        } }
    >
        { __( 'WDS Default Block' ) }
    </h2>
</header>
```

Now you are able to see the Text Options panel and set text color.

## Other Options
![](https://dl.dropbox.com/s/kvo859yisi1myn6/Screenshot%202018-04-24%2012.20.11.jpg?dl=0)

A component to allow for adding a CSS animation to your Block.

### Usage

First, import the `InspectorControls` block from core Gutenberg.
``` javascript
const {
	InspectorControls,
} = wp.blocks;
```

This is added to a block by first importing the `OtherOptions` functions.
``` javascript
import OtherOptions, { OtherOptionsAttributes, OtherOptionsClasses } from '../../components/other-options';
```

Next, the `attributes` for the Other Options need to be included in your Block. Below, we are using the Default Block as an example.
``` javascript
attributes: {
    message: {
        type: 'array',
        source: 'children',
        selector: '.content-block',
    },
    ...OtherOptionsAttributes,
},
```

In the `edit` function of your block, include the `InspectorControls` panel and our imported `OtherOptions` component.
``` javascript
!! props.focus && (
    <InspectorControls key="inspector">
        { OtherOptions( props ) }
    </InspectorControls>
),
```

Finally, display the `OtherOptions` classes and inline styles as seen below. Again, this example utilizes the Default Block. This needs to be added in both the `edit` and `save` functions.
``` javascript
<section
    key="editable-content-example-block-with-options"
    className={ classnames(
        props.className,
        ...OtherOptionsClasses( props ),
    ) }
>
```

Now you are able to see the animation play when loading the page on the frontend. Animations do not trigger in the dashboard.

## Search
A component that, currently, makes a search query from `from this.apiQueryURL = ( query ) => wpApiSettings.root + wp/v2/posts?search=${ query }&filter[posts_per_page]=-1;` using the REST API.

The `onQueryChange` prop is a callback function that can be used to set our state or attributes with data passed up from our Search component. Returns an array of post objects.

### Usage
``` javascript
import Search from '../../components/search';

<Search onQueryChange={ this.returnQueryData } />

// responseQuery = array of posts
returnQueryData( responseQuery ) {
    this.setState( { queriedPosts: responseQuery } );
}
```

The onQueryChange returns an object `response`:
``` javascript
response.string, // query string
response.data, // array of objects
response.isLoaded, // loaded status boolean — true when complete
```

## Loading
A component than outputs a loader image container. Nothing fancy.

The default class name is wp-block-loader, the default spinner is /wp-includes/images/spinner-2x.gif, and the height and width both default to 25.

### Usage
``` javascript
import Loader from '../../components/loader';

<Loader className="STRING" loader="URL" width="INT" height="INT" />
// or
<Loader />
```

## Block Title
A component that outputs a simple Block Title field.

This will allow us to use a simple input for the Block Title itself as well as call a component for Block Title output which guarantees the same markup being used for Block Titles whenever and wherever this component is used.

### Usage
Import the `BlockTitle` functions.
``` javascript
import BlockTitle, { BlockTitleAttributes, BlockTitleOutput } from '../../components/block-title';
```

Add `BlockTitleAttributes` to our block. Below we are using the Hero as an example.
``` javascript
attributes: {
    message: {
        type: 'array',
        source: 'children',
        selector: '.content-block',
    },
    alignment: {
        type: 'string',
    },
    ...BlockTitleAttributes,
},
```

Display the `BlockTitle` input in the `edit` function.
``` javascript
<BlockTitle
    { ...props }
/>
```

Display the output of the Block Title in the `save` function.
``` javascript
<BlockTitleOutput
    { ...props }
/>
```

## Button Link
A component that outputs a set of fields to add Button Text and search for a post, by title, or enter a URL for a Button Link. This will output a link stylized to look like a button.

### Usage
Import the `ButtonLink` functions.
``` javascript
import ButtonLink, { ButtonLinkAttributes, ButtonLinkOutput } from '../../components/button-link';
```

Add `ButtonLinkAttributes` to our block. Below we are using the Call To Action as an example.
``` javascript
attributes: {
    message: {
        type: 'array',
        source: 'children',
        selector: '.content-block',
    },
    ...ButtonLinkAttributes,
},
```

Display the `ButtonLink` input fields in the `edit` function. Here, you can customize the placeholder text as seen below.
``` javascript
<ButtonLink
    placeholder={ __( 'Add Button Text Here' ) }
    { ...props }
/>
```

Display the output of the Button Link in the `save` function.
``` javascript
<ButtonLinkOutput
    { ...props }
/>
```

## MultiSelect

### Usage

## Search Edit Component
A component to display a list of content (posts, pages, users, custom post type) which can be added or removed to display the content in a grid.

### Usage
Import the `SearchEditComponent` functionality:
```
import SearchEditComponent from '../../components/search-edit-component';
```

In the block attributes, set the `queryFor` value to the type of content you would like to display - for example, "posts" or "users".
```
queryFor: {
    type: 'string',
    default: 'users',
},
```

Display the component by adding it as the output for the `edit` function of your block.
```
edit: SearchEditComponent
```