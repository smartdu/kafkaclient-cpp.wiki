1、Type
数据类型，有BOOLEAN，INT8，INT16，INT32，INT64，STRING等，它有read，write两个抽象函数，从ByteBuffer中读，写数据

2、Field
有点像C/C++结构体的字段，它有字段名，字段描述，字段的类型（Type），是否有默认值，以及默认值

3、ArrayOf
相同Type的数组，类似BOOLEAN field[12];

4、Schema
结构体的定义，它是一个Field容器也是一个Type。