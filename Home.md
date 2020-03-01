# react-formguards


## &lt;ValidatedForm /&gt;

Replaces a normal [`form`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) tag.

### Props

#### `onSubmit`
Gets called on form submit, only when all `FormGuard` tags are satisfied (their `validatesWith` functions return `true`.  

|   |   |
|---|---|
| `event` | [`submit event`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit_event) This is the event you'd normally get when submitting a [`form`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) |
| `values` | Object containing the values of all the form fields, indexed by field [`name`](https://developer.mozilla.org/en-US/docs/Web/API/Element/name) attribute |
| `reset` | Function that will reset the form when called. |

#### `formVals`
Pass an object, keyed by field [`name`](https://developer.mozilla.org/en-US/docs/Web/API/Element/name) attribute, to give the form initial values. 

#### `useFieldsets` (default: false)
Pass true and the values passed to onsubmit will be in an object hierarchy dictated by fieldset nesting within the form.  See: [example-fieldsets](https://michaellasky.github.io/react-formguards/#fieldsets)

## &lt;FormGuard /&gt;

The `FormGuard` component encapsulates the form error messages, as well as the validation functions that determine when that message should be shown.  

If the validation fails, then the `FormGuard` `children` are shown.  `children` is usually an error message string, but could be any HTML.  The children are wrapped in a [`span`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/span) tag which has the CSS class `.validation-error`.  Any form elements associated with the failed validation have the CSS class `.input-invalid` applied.

### Props

#### `watches` 
A string or array of strings representing which form field names to watch.  
  
#### `validatesWith` 
A function that receives the values of the fields described by the `watches` prop, and returns true if the parameter values should be considered valid.   

* If the `watches` prop is a string, then `validatesWith` will receive one argument, the value of the field with [`name`](https://developer.mozilla.org/en-US/docs/Web/API/Element/name) attribute matching the `watches` string.    

* If the `watches` prop is an array of strings, then `validatesWith` will receive multiple arguments, the value of each corresponding form field. 