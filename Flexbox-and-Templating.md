Anatomy of code from css tricks taken from 
https://css-tricks.com/snippets/css/a-guide-to-flexbox/
 (Links to an external site.)That go from a vertical layout to scaling horizontally when we resize the browser
I've commented and highlighted each flex box necessary part in our example

.flex-container {     Defining the container
  padding: 0;     
  margin: 0;
  list-style: none; Removes default list dots
  
  display: -webkit-box;     Cross-browser support
  display: -moz-box;
  display: -ms-flexbox;
  display: -webkit-flex;
  display: flex;     Enable flex
  
  -webkit-flex-flow: row wrap; Combination of row orientation and wrap
  justify-content: space-around; Distributes even space around flex items  
}

.flex-item { .     Defining item within container
  background: tomato; Item color
  padding: 5px;
  width: 200px;
  height: 150px;
  margin-top: 10px;
  
  line-height: 150px;
  color: white;
  font-weight: bold;
  font-size: 3em;
  text-align: center;
}