### Scala 写文件
```
import java.io._
object ScalaFileWriter {
  def main(args: Array[String]): Unit = {
    val fileWriter=new FileWriter("file.txt")
    fileWriter.write("scala file writer")
    fileWriter.flush()
    fileWriter.close()
  }
}
```
### Scala 读文件
```
import scala.io._

object ScalaFileReader {
  def main(args: Array[String]): Unit = {
    //读取文件
    val file=Source.fromFile("D:\\scala\\doc\\api\\package.html")
    //返回Iterator[String]
    val lines=file.getLines()
    //打印内容
    for(i<- lines) println(i)  
    //关闭文件
    file.close();
  }
}
```



### 网络 IO
```
import java.net.{URL, URLEncoder} 
import scala.io.Source.fromURL

object NetworkIO {
  def main(args: Array[String]): Unit = {
    print(fromURL(new URL("http://www.baidu.com")).mkString)
  }
}
```
### 正则匹配
```
object RegexMatch {
  def main(args: Array[String]): Unit = {
    val sparkRegex="(\\d+)\\.(\\d+)\\.(\\d+)\\.(\\d+)".r
    for(matchString <- sparkRegex.findAllIn("192.168.1.1"))
    {
      println(matchString)
    }
  }
}
```

### 基础语法
```
匿名方法
val addOne = (x:Int)=>println(x)
偏函数
val addO = (x:Int,y:Int)=>{println("hello world");x+y}
val addOPartical = addO(1,_:Int)
正规方法
def add(x:Int,y:String) = {
  println(x)
  println(y)
}

基础类
class caculate{
  val brand : String = "hm"
  def add(x:Int) : Int = x+1
}
val calc = new caculate
构造函数
class caculate(brand:String){
  def add(x:Int) : Int = x+1
}

方法和函数
class tfuntion{
  val value = 10
  val c = {()=>value+1}
  val co = {value+2}
}
tf = new tfuntion
tf.c
tf.co

继承
class scaculate(brand:String,name:String) extends caculate(brand){
  def log(x:Int,y:String) = math.log(x)
}

特质
trait Car{
  val brand:String
}
trait Level{
  val price : Int
}
class BENZ extends Car with Level{
  val brand = "Benz"
  val price = 20
}
泛型
trait Cache[K,V]{
  def get(key:K) : V
}
方法泛型
def remove[K](key:K){
  key
}

apply 方法
class Foo{}
obejct FooMaker{
  def apply() = new Foo
}
val newFoo = FooMaker
或者
class Bar {
  def apply() = 0
}
val bar = new Bar

单例对象
object Timer{
  val count = 0
  def currentCount():Long={
    count += 1
    count
  }
}
调用方法:
Timer.currentCount()

单例对象可以和类具有相同的名称，此时该对象也被称为“伴生对象”。我们通常将伴生对象作为工厂使用。
下面是一个简单的例子，可以不需要使用’new’来创建一个实例了。
class Bar(foo:String)
object Bar{
  def apply(foo:String) = new Bar(foo)
}
模式匹配
val times = 1 
times match {
  case 1 => "One"
  case 2 => "Two"
  case _ => "Other"
}

def bigger(o:Any):Any = {
  o match {
    case i:Int => "Int"
    case _ => "default"
  }
}


case class Calculator(brand: String, model: String)
val hp20b = Calculator("HP", "20B")
val hp30b = Calculator("HP", "30B")

def calcType(calc: Calculator) = calc match {
  case Calculator("HP", "20B") => "financial"
  case Calculator("HP", "48G") => "scientific"
  case Calculator("HP", "30B") => "business"
  case Calculator(ourBrand, ourModel) => "Calculator: %s %s is of unknown type".format(ourBrand, ourModel)
}

异常捕获
try {
  remoteCalculatorService.add(1, 2)
} catch {
  case e: ServerIsDownException => log.error(e, "the remote calculator service is unavailable. should have kept your trusty HP.")
} finally {
  remoteCalculatorService.close()
}

列表 List
val numbers = List(1,2,3,34)


```
## scala细节

```
val name = "zuston"
throw new SparkException(s"hello world,hello $name")
```

此种写法只针对于无参数无 return  
```
val f : () => Unit = () => {println("hello world")}
等同于
val f : Function0[Unit] = () => {println("hello zuston")}
等同于
val f = () => {println("hello shacha")}
```


