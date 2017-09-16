# Lucene笔记
### 一、Lucene下载
  官方网站：http://lucene.apache.org/ 
  下载地址：http://archive.apache.org/dist/lucene/java/
### 二、Lucene实现全文检索的流程图
  ![](http://omlw5kyym.bkt.clouddn.com/1.png)
  全文检索的流程：索引流程、搜索流程
      索引流程：采集数据—》文档处理存储到索引库中
      搜索流程：输入查询条件—》通过lucene的查询器查询索引—》从索引库中取出结—》视图渲染
### 三、常用搜索方式
  -创建查询对象的方式
       通过Query子类来创建查询对象
           Query子类常用的有：TermQuery、NumericRangeQuery、BooleanQuery
           不能输入lucene的查询语法，不需要指定分词器
       通过QueryParser来创建查询对象（常用）
           QueryParser、MultiFieldQueryParser
           可以输入lucene的查询语法、可以指定分词器
       -通过Query子类来创建查询对象
           TermQuery 精确的词项查询
           ![](http://omlw5kyym.bkt.clouddn.com/2.png)
       -NumericRangeQuery 数字范围查询
           ![](http://omlw5kyym.bkt.clouddn.com/3.png)
       -BooleanQuery 组合查询
           ![](http://omlw5kyym.bkt.clouddn.com/4.png)
           组合关系代表的意思如下: 
              1、MUST和MUST表示“与”的关系，即“并集”。 
              2、MUST和MUST_NOT前者包含后者不包含。 
              3、MUST_NOT和MUST_NOT没意义 
              4、SHOULD与MUST表示MUST，SHOULD失去意义； 
              5、SHOUlD与MUST_NOT相当于MUST与MUST_NOT。 
              6、SHOULD与SHOULD表示“或”的概念。
  -通过QueryParser创建查询对象
        -QueryParser 通过QueryParser来创建query对象，可以指定分词器，搜索时的分词器和创建该索引的分词器一定要一致。
                     还可以输入查询语句。
        -MultiFieldQueryParser  多域查询
         ![](http://omlw5kyym.bkt.clouddn.com/5.png)



