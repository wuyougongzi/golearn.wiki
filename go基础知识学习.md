# 第一阶段：go基础知识点理解
## 1 反射
 反射特性有点类似java的反射，需要注意的是包里面大写开头的变量，函数是public属性的，可被外部调用，小写开头都是private属性的。省略关键字public及private
## 2 go内置基本数据类型
 1 go中没有字符类型，字符类型是rune类型，rune类型是int32的别称 字符串类型需要注意编码，比如中文字符在utf-8中占3个字节，不是一个字节。  
 2 slice是很灵活的数据用法，跟c++中的vector差不多，需要注意到是go支持用myArray[first:last]这样的方式基于数组生成数组切片
## 3 go接口interface
 go中的interface是比较灵魂的语法，舍弃了c++继承的特性，抽象出了接口，只要实现了接口中的方法，就可以很方便的通过接口动态绑定类型，实现多态的效果
## 4 goroutines
 goroutine不太好翻译，示例原文解释：A goroutine is a lightweight thread of execution.个人感觉是轻量级的线程，是go能用很简洁的语言支持并发的重要特性，指定go开头的func即可，往后看的话会发现goroutine配合其他特性使用才是关键
## 5 go error类型
 go直接内置了error类型，没有像c++或者java类型采用异常，程序中能够很方便的指定并返回错误信息，另外如果自定义Error数据类型，需要实现Error接口，类似于下面，使用时argError可动态转换成error类型 
 
    type argError struct {      
        arg  int  
        prob string    
    }  
    func (e *argError) Error() string {  
        return fmt.Sprintf("%d - %s", e.arg, e.prob)  
    } 

## 6 go cannel使用
是用于goroutine之间的通信的通用类型，使用时必须指定其数据类型，主要有无缓冲区channel和有缓冲区大小两种。
使用方式如下： msg := make(chan string,2)  msg是一个string数据类型的chan且缓冲区大小为2，duxiechan中的数据时使用<-
data <- msg 表示读msg的中的数据到data里面， msg <- data表示将data的数据写到msg中 

## 7 go select
select ，case的类似于switch， case的用法，但是select的仅限于选择chan类型数据

## 8 go sort
go 语言提供的sort排序接口，import "sort" 包即可引用sort进行排序，比如sort.StringsAreSortedf(strArr),对字符串类型数组排序。
sort.IntsAreSorted（intArr），对整型类型数组排序，还有其他接口查看go源码查找
go sort扩展，强调自定义go sort排序的数组需要是一个自定义数据类型，并且该类型实现 Len()（数组长度），Less（）（自定义数据类型小于号规则）， Swap(i,j int) 提供下标为i，j的数组中数据的交换函数。

## 9 go panic和defer
一些用于处理错误函数和关键字。具体用法查看相关代码。

## 10 go 其他一些库简单介绍
go 提供强大的函数库，简单介绍sha1-hash加密，go base64编码及解码。go url标准解析库。

#代码示例说明
以上记得内容基本上是根据自己的理解记得一些初学时遇到的问题，另外初学阶段示例代码大多来自 https://gobyexample.com/

初学阶段，也是第一阶段，了解基本的语法和一些简单的使用库。然后可以动手，写一些简单的程序。
进入下一阶段，熟悉基本上语法，动手实现一些基本的数据结构类型。

