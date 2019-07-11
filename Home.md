本次的探究来源于对ebay平台API返回的response的研究,可能不一定适合所有的对象转成数组,但初步测试也可以用,只是一些特殊的情况可能要作一些处理.

背景:对于EBAY的返回,都是转成了对象,而且还有很多的属性是private的,这不方便数据的PHP提取,所以想要把这个对象转成数组,又不想丢失非public的属性

本来想着这个对象转数组用json的不行,也就将就着用吧,可是有一天,看着PHP的魔术方法时,有看到__set_state这个方法,当时就觉得这个魔术方法貌似都没有用过,就看了一下,然而,看到其说明后,瞬间想到是不是可以用来转换对象和数组

想不如做,于是就拿EBAY的返回来作为参考

首先,在php.net里,有这么一段说明
从PHP5.1.0起,当调用var_export导出类时,__set_state方法将被调用,出于好奇,就想知道这个导出是什么样子的,于是就直接进行了导出,导出结果是一个字符串,还是分了行的字符串,并且,还是带着引号之类的字符串

看到这,再往细一点看,凡是有类的地方,都有'__set_state'(字样,且是单独成行,这时想法来了,是不是可以将这样的几行直接给替换掉,然后直接把字符串转成数组?

想做就做,反正试一下又没关系,大不了失败而已
```
$pattern = '/(.*)__set_state\(/';
$subject = preg_replace($pattern, '', $subject);
```
然而替换过后,我发现使用eval后提示有问题,再仔细看了一下数组,原来是一个最基本的问题()都是成对出现的,我把前面的括号去了,但是后面还有一个括号没去,造成了错误,一般这个右括号都是两个一起出现的,这不就好办了吗?
```
$pattern = '/\)\)/';
$subject = preg_replace($pattern, ')', $subject);
```
最后拿结果一看,嘿嘿,效果还不错,再最后整理了一下,得到的结果如下:

```
/**
 * 将对象转换成数组
 * @author tauichen 2019-06-28
 * @param $obj object
 * @return $return []
 */
if (!function_exists('objectToArray')) {
    function objectToArray($obj)
    {
        $return = [];
        if (!is_object($obj)) {
            return $return;
        }
        $subject = var_export($obj, true);
        $pattern = '/(.*)__set_state\(/';
        $subject = preg_replace($pattern, '', $subject);
        $pattern = '/\)\)/';
        $subject = preg_replace($pattern, ')', $subject);
        eval('$return = ' . $subject . ';');
        return $return;
    }
}
```
