## Практика
Создать новый проект SauceDemo
Расшарить на Github и пригласить ментора в коллабораторы
Создать новый Java-класс, в нем для ресурса
   https://www.saucedemo.com/ составить список локаторов, можно искать на
   ВСЕХ страницах приложения (driver.findElement(<локатор>)) для КАЖДОГО из
   примеров локаторов ниже:

*    id
*    name
*    classname
*    tagname
*    linktext
*    partiallinktext
*    xpath:
- поиск по атрибуту, например By.xpath("//tag[@attribute='value']");
- поиск по тексту, например By.xpath("//tag[text()='text']");
- поиск по частичному совпадению атрибута, например
  By.xpath("//tag[contains(@attribute,'text')]");
- поиск по частичному совпадению текста, например
  By.xpath("//tag[contains(text(),'text')]");
- ancestor, например //*[text()='Enterprise Testing']//ancestor::div
- descendant
- following
- parent
- preceding
- 
Подсказка: XPath Axes
- *поиск элемента с условием AND, например
  //input[@class='_2zrpKA_1dBPDZ' and @type='text']
  • css:
- .class
- .class1.class2
- .class1 .class2
- #id
- tagname
- tagname.class
- [attribute=value]
- [attribute~=value]
- [attribute|=value]
- [attribute^=value]
- [attribute$=value]
- [attribute*=value]
- Подсказка: https://www.w3schools.com/cssref/css_selectors.asp

##   Домашнее задание

1. Продолжаем в проекте SauceDemo
2. Закончить поиск локаторов после практики
3. Создать отдельный Java-класс с тестом, сценарий:
   a. Залогиниться
   b. Добавить товар в корзину
   c. Перейти в корзину
   d. Проверить (assertEquals) стоимость товара и его имя в корзине
4. Создать Pull Request и добавить ментора в коллабораторы