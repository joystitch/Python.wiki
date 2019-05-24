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
  
5. By.linkText()  即通过超文本链接上的文字信息来定位元素，这种方式一般专门用于定位页面上的超文本链接  
`WebElement aboutLink = driver.findElement(By.linkText("About Google"));`  

6. By.partialLinkText()  
`WebElement aboutLink = driver.findElement(By.partialLinkText("About"));`    

7. By.xpath()  
绝对路径以单/号表示，而下面要讲的相对路径则以//表示，这个区别非常重要。另外需要多说一句的是，当xpath的路径以/开头时，表示让Xpath解析引擎从文档的根节点开始解析。当xpath路径以//开头时，则表示让xpath引擎从文档的任意符合的元素节点开始进行解析。而当/出现在xpath路径中时，则表示寻找父节点的直接子节点，当//出现在xpath路径中时，表示寻找父节点下任意符合条件的子节点，不管嵌套了多少层级（这些下面都有例子，大家可以参照来试验） 
`driver.findElement(By.xpath("//*[@id='J_login_form']/dl/dt/input[@id='J_password']"));`  

8. By.cssSelector()  



