## `$.changeUrlParameter(currSearch, key, value)`
Changes a parameter in the url, to the value passed.

**`currSearch`**

The current search from URL. Get this using `$.getCurrentSearch();`

**`key`**

The name of the parameter to change.

**`value`**

The new value of the parameter

**Returns**

The new search.

## `$.getUrlParameter(params, key, forceMultiple)`
Get the current value of a parameter from the url.

**`params`**

The current search from URL. Get this using `$.getCurrentSearch();`

**`key`**

The name of the parameter to get value for. This argument supports using regex for getting multiple parameter values.

**`forceMultiple`**

Optional parameter. Whether or not to force the function to return an array of values, even when there are 0 or 1 results. Default: `false`

**Returns:**

Object containing the values found, where the property name is the parameter name from URL.

If `forceMultiple` is `false`, and there is only one result, the function returns that result as a string.

If `forceMultiple` is `false`, and there is no results, the function returns `undefined`.

## `$.removeUrlParameter(params, key)`
Removes a parameter from the url.

**`params`**

The current search from URL. Get this using `$.getCurrentSearch();`

**`key`**

The name of the parameter to remove from url.

**Returns:**

The new search, with the parameter removed.


## `$.getCurrentSearch()`
Get the current search from URL.

**Returns:**

The current search from URL in browser.

## `$.trimLeadingSlashes(string)`
Trims the leading slashes from a string.

**`string`**

The string to trim.

**Returns:**

The string without leading slashes.

## `$.trimTrailingSlashes(string)`
Trims the trailing slashes from a string.

**`string`**

The string to trim.

**Returns:**

The string without trailing slashes.

## `$.trimSlashes(string)`
Trims the leading and trailing slashes from a string.

**`string`**

The string to trim.

**Returns:**

The string without leading and trailing slashes.

## `$.getUrlVersion()`
Get the version of the URL plugin installed.

**Returns:**

String containing the version, ex.: "1.0.0"