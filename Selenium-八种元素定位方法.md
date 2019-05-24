1. By.name()  
`WebElement searchBox = driver.findElement(By.name("btnK"));`
2. By.id()  
`WebElement searchBox = driver.findElement(By.id("gbqfba"));`  
3. By.tagName()  
`List<WebElement> buttons = driver.findElements(By.tagName("button"));`
4. By.className()    className属性是利用元素的css样式表所引用的伪类名称来进行元素查找的方法  
```
.buttonStyle{

    width: 50px;

    height: 50px;

    border-radius: 50%;

    margin: 0% 2%;

}
```  
`<button name="sampleBtnName" id="sampleBtnId" class="buttonStyle">I'm Button</button>`  
`driver.findElement(By.className("buttonStyle"))`  

