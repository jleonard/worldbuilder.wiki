The `initial` mixins can be used to reset a css property back to it's initial value.  

**Example**  
```css  
.my-class{
  text-decoration: underline;
}

.my-class:hover{
  #initial._(text-decoration); // sets to text-decoration: none;
```  

| mixin  | css value |
|---|---|
| #inital._(position)  | static  |
| #initial._(top)  | auto  |
| #initial._(right)  | auto  |
| #initial._(bottom)  | auto  |
| #initial._(left)  | auto |
