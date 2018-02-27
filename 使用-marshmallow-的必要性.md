Flask-RESTful 推荐处理output的方式把**模型**和**输出**绑定的太紧密。实例转换成JSON对象是刚需，但接口输出往往很多变。
[quotes-api-flask-sqlalchemy](http://marshmallow.readthedocs.io/en/latest/examples.html#quotes-api-flask-sqlalchemy)