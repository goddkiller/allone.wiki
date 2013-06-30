###Javascript编码规范

####语言规范

#####变量

	变量声明必须加上var关键字。   
	如果不加var，会使变量泄露到全局。

#####常量    

	常量的形式，必须形如NAMES_LIKE_THIS，由大写字母或者下划线组成

#####分号
	
	语句必须以分号结束

	var myFunc = function() {
	  return 42;
	}  // No semicolon here.

	(function() {
	  // ...
	})(); //会报js错误;

#####块内函数生声明

	不允许在块内声明一个函数, 允许函数表达式。
	if (x) {
	  function foo() {}
	}
	=>
	if (x) {
	  var foo = function() {}
	}

#####基本类型的封装
	
	不要对基本类型进行封装
	var x = new Boolean(false); //绝对不必要而且很易出问题的做法
	typeof new Boolean(0) == 'object';

#####多级原型

	prototype的继承方式，不推荐使用。推荐使用第三方库提供的extend，inherits等方法。

#####类方法定义
	
	推荐使用：
	Foo.prototype.bar = function() {
	  /######... */
	};
	不推荐：
	function Foo () {
		this.bar = function () {...}
	}
 
#######闭包

 	无法避免使用时，请小心。
    var myFunc = (function (num) {
        var me = this;
    
        return function () {
            num; // 2
            me == window; // true;
        };
    })(2);
    myFunc();
    谨慎，闭包在与dom关联时，会引起循环引用	
    function init() {
        var lis = ul.getElementsByTagName('li');
        baidu.array.each(lis, function (item) {
            item.onclick = function (e) {
                e = e || window.event;
                // ......
            };
        }
    }
    init();

######eval()

 	除了ajax返回结果解析外，不使用

######with

 	不使用。
 	使用 with 让你的代码在语义上变得不清晰. 
 	而且with会效率低下。

######this

 	只在对象构造器、方法和闭包内使用，尽量不在闭包内使用。

	直接调用时，this指针为Globel Object，浏览器端为window。
	方法调用时，this指针为方法所属对象。如a.b.c()，this指针为a.b。
	构造器调用时，解析器会创建一个Object，this指针为这个Object，默认这个Object会被返回
	apply或call可以通过第一个参数指定调用时的this指针。
 
######for-in

 	只对{}对象使用
 	对 Array 用 for-in 循环有时会出错. 因为它并不是从 0 到 length - 1 进行遍历, 而是所有出现在对象及其原型链的键值.

######Array和Object直接量

 	请不要用new Array和new Object，而是使用直接量

######修改内置对象的prototype

 	不允许修改

IE下的条件注释

	不允许使用 /*@cc_on if (@_jscript) { return 2######@*/  3; /*@ } @*/

####编码风格

#####命名
	
	一般的驼峰习惯， functionNamesLikeThis, variableNamesLikeThis, ClassNamesLikeThis, EnumNamesLikeThis, methodNamesLikeThis, 和 SYMBOLIC_CONSTANTS_LIKE_THIS.

######getter和setter

	对getter和setter不做要求，可以直接修改成员变量的值。但如果使用了getter/setter，请命名为getFoo()和setFoo()，如果是布尔类型，使用isFoo();
	也可以使用jquery风格 foo()是getter，foo(aFoo)是setter。但在一个项目中，请保持一致。

######命名空间

	建议使用，不做要求。

######私有成员

	私有成员变量，都由下划线开头， _aPrivateVariable。

#####代码格式化

######不要省略if、while、for、do的块
	
	if (maybeTrue) doOneThing(); 
	=>
	if (maybeTrue) {
		doOneThing();
	}

	while (maybeFalse) doSomeThing();
	=> 
	while (maybeFalse) {
		doSomeThing();
	}

######关键词、操作符前后、左括号左边右括号右边，需要空格
	
	if (1 > 2 && 3 > 4) {...}

######函数参数的空格

	function bar(argu1, argu2) {
	
	}	

######所有缩进使用tab或4空格

	foo.setFooFunction(function () {
		doSomeThing();
	})//匿名函数同样缩进

######空行
	
	使用空行来划分一组逻辑

#####延迟初始化

	允许，但请注意对变量延迟初始化，一定不能没声明

#####字符串

	使用'优先于"

####Good Practice

#####条件(if和switch)
######分支排列顺序
	
	按执行频率排列分支的顺序   
	1.阅读的人容易找到最常见的情况，增加可读性。
	2.提高执行效率

######条件判断的陷阱
	
	这些值是false
	false、null、undefined、字符串： ''、数字： 0、数字： NaN

	在条件判断中不要使用
	if (a == true) {...} //bad! [] == false 
	if (a == false) {...} //bad! 
######多重条件时，建议用case替换if

    // 替换前，使用if：
    if (type === 0) {
        call0();
    } else if (type == 1) {
        call1();
    } else {
        callOther();
    }
           
    // 替换后，使用case：
    switch (type) {
	    case 0:
	        call0();
	        break;
	    case 1:
	        call1();
	        break;
	    default:
	        callOther();
	        break;
    }

#####类型监测

######typeof监测普通类型

	typeof 1;     // number
    typeof '';    // string
    typeof false; // boolean
    typeof void(0); // undefined

######instanceof

	instanceof作为类型监测可以应对绝大部分情况。

######toString
	
	Object.prototype.toString.call(a) == '[object String]'

#####字符串

######字符串拼接

	在ie6,7仍未被彻底淘汰之前，还是应该用array的push替代+=
    var str = [];
    for (var i = 0, len = list.length; i < len; i++) {
        str.puzh('<div>' + list[i] + '</div>');
    }
    dom.innerHTML = str.join('');

######replace

	replaceValue参数可以是一个字符串或一个函数。当replaceValue是一个函数时，将对每一个匹配项进行调用，将返回的文本替换匹配文本。
    'borderLeftStyle'.replace(/[A-Z]/g, function ($0) {
        return '-' + $0.toLowerCase();
    });
######split

	split方法将字符串分割成数组，separator可以是一个字符串，或是一个正则表达式。

#####遍历

######数组长度的变量保存
	
	for (var i = 0, len = list.length; i < len; i++) {
        // ...
    }

######倒序遍历
	
	当遍历的顺序无关时，建议使用倒序遍历。
	var len = list.length;

    while (len--) {
        var item = list[len];
    }