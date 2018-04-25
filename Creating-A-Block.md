# Creating A Block

Here we'll look at the creation of a single block - the WDS Default Block - as a guide on how to create and setup, manage, and edit blocks.

## File Structure

The main files for our blocks are:
- `index.js` (the main JS file housing everything you'll see below)
- `editor.scss` (styles to be delivered to the editor when editing blocks)
- `style.scss` (styles to be delivered to the front-end)
- `render.php` (if this is a dynamic block, the PHP output should be placed in this file)

## File Doc Comment

First things first, we want to make sure the block we're creating is easily identifiable when another dev opens the file. We'll accomplish that with a file doc comment at the top of the `index.js` file like so:

``` javascript
/**
 * BLOCK: Default Block
 *
 * This block was meant to be duplicated.
 * It serves as the starting point for new blocks. 😀
 */
```

## External Dependencies

For most blocks there will be external dependencies we will need to import. In this case, we are importing the `classnames` dependancy:

``` javascript
/**
 * External dependencies
 */
import classnames from 'classnames'; // Import NPM libraries here.
```

## WordPress Dependecies

Of course, we will also need some WordPress dependencies. These will range from i18n functionality, to blocks, to components and beyond. Here, and on all of our blocks, we need the i18n functionality and a few blocks for use in building our Default Block.

``` javascript
/**
 * WordPress dependencies
 */
const { __ } = wp.i18n;
const {
	InspectorControls,
	registerBlockType,
	RichText,
} = wp.blocks;
```

## Internal Dependencies

Next, we'll want to import any internal dependencies. These will consist of our styles and any other requirements for the particular block.

Here, we're importing `style.scss` only as we don't have an `editor.scss` file in the Default Block.

Next, we want to import the global Background Options components we have created. This will allow for the setting of background options like background image, background color, background video, text color, and animation type.

``` javascript
/**
 * Internal dependencies
 */
import './style.scss';

// Import all of our Background Options requirements.
import BackgroundOptions, { BackgroundOptionsAttributes, BackgroundOptionsClasses, BackgroundOptionsInlineStyles, BackgroundOptionsVideoOutput } from '../../components/background-options';

// Import all of our Text Options requirements.
import TextOptions, { TextOptionsAttributes, TextOptionsInlineStyles } from '../../components/text-options';

// Import all of our Other Options requirements.
import OtherOptions, { OtherOptionsAttributes, OtherOptionsClasses } from '../../components/other-options';
```

## Building The Block

Now we can begin to build the actual block! Of course, the first thing we want is to include a descriptive doc block so the next dev who comes along knows what they are looking at.

``` javascript
/**
 * Register block
 *
 * @link https://wordpress.org/gutenberg/handbook/block-api/
 * @param  {string}   name     Block name.
 * @param  {Object}   settings Block settings.
 * @return {?WPBlock}          The block, if it has been successfully
 *                             registered; otherwise `undefined`.
 */
```

Start by hooking into the core `registerBlockType` block and setting our block name. Our name space will always be `wds/` followed by the block name; in this case, `default`.

``` javascript
export default registerBlockType( 'wds/default', { // Namespaced with 'wds/', lowercase, hyphenated.
```

We want to be able to identify our block when adding or editing, so we need to set some values next. This will help determine the category the block displays in as well as its icon and any helpful keywords to aide in searching for the block.

``` javascript
// Localize title using wp.i18n.__()
title: __( 'WDS Default Block: Duplicate Me' ),
// Description: Write a quick description.
description: __( 'Optional description.' ),
// Category options: common, formatting, layout, widgets, embed.
category: 'common',
// Can use a Dashicon (see https://developer.wordpress.org/resource/dashicons/) or an imported SVG.
icon: 'sos',
// Limit to 3 keywords/phrases. Users will see your block when they search using these keywords.
keywords: [
    __( 'Options' ),
    __( 'Editable' ),
    __( 'Multiline' ),
],
```

Now we need to set the actual attributes for our block. This block is going to have one editable field - a `RichText` editor. However, it will also have a number of additional attributes in the form of our Background Options discussed above. Because we want each block to be able to be built quickly and with DRY code in mind, we have broken the attributes for our various options into individual files, which are then imported into the block (seen in the *Internal Dependencies* section above).

The attribute settings for our blocks will always look like some variation of the following, depending on how many individual fields your block will contain:

``` javascript
// Set for each piece of dynamic data used in your block.
// https://wordpress.org/gutenberg/handbook/block-api/attributes/
attributes: {
    message: {
        type: 'array',
        source: 'children',
        selector: '.content-block',
    },
    ...BackgroundOptionsAttributes,
    ...TextOptionsAttributes,
    ...OtherOptionsAttributes,
},
```

## The Edit Function

Now we need to determine what happens with this block in the dashboard when adding and editing it. Let's start by kicking off our `edit` function:

``` javascript
// Determines what is displayed in the editor.
// https://wordpress.org/gutenberg/handbook/block-api/block-edit-save/#edit
edit: props => {
```

Here we're passing in `props` so we have access to them throughout our function.

Next, we need to create a small function to handle the `onChange` event of the `RichText` editor we'll be using in a bit. This same basic format works for most blocks.

``` javascript
// Event handler to update the value of the content when changed in editor.
const setMessageAttribute = value => {
	props.setAttributes( { message: value } );
};
```

Now we need to tell WordPress what to actually display when the block is added to the post or page.

First, we need to start our `return`. This block contains Background Options, so we'll need to check and see if it  is in focus. If it is, we want to display our Background Options in the Inspector Controls panel, or the sidebar visible when editing blocks.

``` javascript
// Return the markup displayed in the editor, including a core Editable field.
return [
    !! props.focus && (
        <InspectorControls key="inspector">
            { BackgroundOptions( props ) }
            { TextOptions( props ) }
            { OtherOptions( props ) }
        </InspectorControls>
    ),
```

Now we need to output the actual editable pieces of our block. For this block, the only editable field is the `RichText` editor. However, there are a handful of other attributes we need to check for and display.

First, our section tag needs to check for our various background options - this is done by invoking the various Background Option functions we imported in the *Internal Dependencies* section above.

Next, even though it's not editable, we want to display a simple `heading` tag housing an `h2` with our block title for ease of use.

Finally, we add our `RichText` block. You'll notice that the `setMessageAttribute` callback we created earlier is in use here and will fire `onChange`. Whenever the contents of the block are updated, the attribute's value will also be updated.

``` javascript
        <section
            key="editable-content-example-block-with-options"
            className={ classnames(
                props.className,
                ...BackgroundOptionsClasses( props ),
                ...OtherOptionsClasses( props ),
            ) }
            style={ {
                ...BackgroundOptionsInlineStyles( props ),
                ...TextOptionsInlineStyles( props ),
            } }
        >

            { BackgroundOptionsVideoOutput( props ) }

            <header className="content-block-header">
                <h2
                    style={ {
                        color: props.attributes.textColor ? props.attributes.textColor : null,
                    } }
                >
                    { __( 'WDS Default Block' ) }
                </h2>
            </header>

            <RichText
                tagName="div"
                multiline="p"
                className="content-block"
                placeholder={ __( 'To customize this block, click on "Show Advanced Settings"' ) }
                onChange={ setMessageAttribute }
                value={ props.attributes.message }
                focus={ props.focus }
                onFocus={ props.setFocus }
            />
        </section>,
    ];
},
```

## The Save Function

What good is a block if we're not displaying it on the frontend?? The `save` function is what powers the display of our block to users (unless we're building a dynamic block which will render via PHP).

The contents of this will look very familiar in comparison to the `edit` function above, so we'll display it all as one solid chunk below. We need to tell WordPress how to render the block on the frontend and we need to pull in any attributes set in the `edit` function - for us, that includes Background Options and the value from our `RichText` block:

``` javascript
// Determines what is displayed on the front-end.
// https://wordpress.org/gutenberg/handbook/block-api/block-edit-save/#save
//
// For dynamic blocks, you can return null here and define a render callback function in PHP.
// https://wordpress.org/gutenberg/handbook/blocks/creating-dynamic-blocks/
save: props => {
    return (
        <section
            className={ classnames(
                props.className,
                ...BackgroundOptionsClasses( props ),
                ...OtherOptionsClasses( props ),
            ) }
            style={ {
                ...BackgroundOptionsInlineStyles( props ),
                ...TextOptionsInlineStyles( props ),
            } }
        >

            { BackgroundOptionsVideoOutput( props ) }

            <header className="content-block-header">
                <h2>{ __( 'WDS Example Block with Options' ) }</h2>
            </header>

            <div className="content-block-content content-block">
                { props.attributes.message }
            </div>
        </section>
    );
},
```

## The Deprecated Function

The last piece of the puzzle is the use of the `deprecated` function. In short, this allows for versioning of our blocks so if we need to add a new field or edit any markup we can version our block without it breaking on the backend. There is a full write-up on the [Block Versioning Wiki Page](https://github.com/WebDevStudios/wds-gutenberg/wiki/Block-Versioning).

For our use here, we'll output the full `deprecated` block -- but be sure to check out the link above to go in-depth into what this function does and why it is important.

``` javascript
deprecated: [
	{
		attributes: {
			message: {
				type: 'array',
				source: 'children',
				selector: '.content-block',
			},
			...BackgroundOptionsAttributes,
			...TextOptionsAttributes,
			...OtherOptionsAttributes,
		},
		save( props ) {
			return (
				<section
					className={ classnames(
						props.className,
						...BackgroundOptionsClasses( props ),
						...OtherOptionsClasses( props ),
					) }
					style={ {
						...BackgroundOptionsInlineStyles( props ),
						...TextOptionsInlineStyles( props ),
					} }
				>

					{ BackgroundOptionsVideoOutput( props ) }

					<header className="content-block-header">
						<h2>{ __( 'WDS Example Block with Options' ) }</h2>
					</header>

					<div className="content-block-content content-block">
						{ props.attributes.message }
					</div>
				</section>
			);
		},
	},
],
} );
```