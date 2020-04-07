# Text使用注意
1.new Text 时需要设置文字方向，不然会报错   
错误方式：`new Text('data')`    
正确方式：`new Text('data',textDirection: TextDirection.ltr)`  