# Global Components

## Search
A component that, currently, makes a search query from `from this.apiQueryURL = ( query ) => wpApiSettings.root + wp/v2/posts?search=${ query }&filter[posts_per_page]=-1;` using the REST API.

The `onQueryChange` prop is a callback function that can be used to set our state or attributes with data passed up from our Search component. Returns an array of post objects.

Usage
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

Usage
``` javascript
import Loader from '../../components/loader';

<Loader className="STRING" loader="URL" width="INT" height="INT" />
// or
<Loader />
```