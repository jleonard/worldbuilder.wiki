The `initial` mixins can be used to reset a css property back to it's initial value.  

**Example**  
```css  
.my-class{
  text-decoration: underline;
}

.my-class:hover{
  #initial._(text-decoration); // sets to text-decoration: none;
```  

**Positioning** 

| property  | less mixin  | css value |
|---|---|---|
| position | #inital._(position)  | static  |
| top | #initial._(top)  | auto  |
| right | #initial._(right)  | auto  |
| bottom | #initial._(bottom)  | auto  |
| left | #initial._(left)  | auto |
| clear | #initial._(clear)  | none |
| float | #initial._(float)  | none |  

**The Box Model**  

| property  | less mixin  | css value |
|---|---|---|  
| box-sizing | #inital._(box-sizing)  | content-box  |
| height | #inital._(height)  | auto  | 
| width | #initial._(width)  | auto  | 
| max-height | #initial._(max-height)  | auto  | 
| max-width | #initial._(max-width)  | auto  | 
| min-height | #initial._(min-height)  | auto | 
| min-width | #initial._(min-width)  | auto | 
| margin | #initial._(margin)  | 0 | 
| margin-top | #initial._(margin-top)  | 0 | 
| margin-bottom | #initial._(margin-bottom)  | 0 |  
| margin-left | #initial._(margin-left)  | 0 | 
| margin-right | #initial._(margin-right)  | 0 | 
| padding | #initial._(padding)  | 0 | 
| padding-top | #initial._(padding-top)  | 0 | 
| padding-bottom | #initial._(padding-bottom)  | 0 |  
| padding-left | #initial._(padding-left)  | 0 | 
| padding-right | #initial._(padding-right)  | 0 | 

**Typography**  

| less mixin  | css value |
|---|---|
| #inital._(font-style)  | normal  | 
| #initial._(font-weight)  | normal  | 
| #initial._(font-variant)  | normal  | 
| #initial._(letter-spacing)  | normal  | 
| #initial._(line-height)  | normal | 
| #initial._(text-transform)  | none |  
| #initial._(text-shadow)  | none |  

**Misc**  

| mixin  | css value |
|---|---|
| #inital._(background-color)  | transparent  | 
| #initial._(background-image)  | none  | 
| #initial._(box-shadow)  | none  | 
| #initial._(cursor)  | auto  | 
| #initial._(overflow)  | visible | 
| #initial._(transform)  | none |  
| #initial._(transition)  | all 0 ease 0 |  
| #initial._(z-index)  | auto | 