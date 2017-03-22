# <DOCTYPE>声明必须是HTML的第一行，位于<html>标签之前。
<DOCTYPE>声明不是html标签；它是指示浏览器关于页面使用哪个HTML版本进行编写的指令。
在HTML4.01中，<!DOCTYPE>声明引用DTD，因为HTML4.01基于SGML。DTD规定了标记语言的规则，这样浏览器才能正确呈现内容。
HTML5不基于SGML，所以不需要引用DTD。
请始终向HTML文档添加<!DOCTYPE>声明，这样浏览器才能获知文档类型。
     1.1什么是DTD，什么是SGML？

文档类型定义（Document Type Definition），DTD的作用是定义XML文档的合法构建模块。它使用一系列的合法元素来定义文档结构。
  标准通用标记语言（Standard Generalized Markup Language,SGML）是现时常用的超文本格式的最高层次标准，是可以定义标记语言的元语言，甚至可以定义不采用<>的常规方式。由于它的复杂，因而难以普及。下面是一个例子
<QUOTE TYPE="example"> 
typically something like <ITALICS>this</ITALICS> 
</QUOTE>
SGML有非常强大的适应性，也正是因为同样的原因，导致在小型的应用中难以普及。HMLT和XML同样派生于它：XML可以被认为是它的一个子集，而HTML是它的一个应用。XML的产生就是为了简化它，以便用于更加通用的目的，比如语义WEB，它已经应用于大量的场合。比较著名的有XHML，RSS，XML-RPC和SOAP。
