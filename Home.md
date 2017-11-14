# ID生成器

ID生成器提供了一些常用的id生成算法，方便从php代码中生成所需的各类id。

* 32位整型id的生成算法
* 64位整型id的生成算法
* 字符串id的生成算法

## 系统函数 uniqid()

获取一个带前缀、基于当前时间微秒数的唯一ID。适用于 PHP 4, PHP 5, PHP 7。

```php
string uniqid ([ string $prefix = "" [, bool $more_entropy = false ]] )
```

此函数不保证返回值的唯一性。 由于绝大多数系统使用 NTP 或者类似服务调整系统的时间，所以系统时间经常发生变化。 此外，进程/线程可能不会返回唯一的 ID。 用 more_entropy 来增加唯一性的概率。

```php
/* A uniqid, like: 4b3403665fea6 */
printf("uniqid(): %s\r\n", uniqid());

/* We can also activate the more_entropy parameter, which is 
 * required on some systems, like Cygwin. This makes uniqid()
 * produce a value like: 4b340550242239.64159797
 */
printf("uniqid('', true): %s\r\n", uniqid('', true));
?>
```


## 雪花算法

Twitter的SnowFlake算法可用于生成一个64位的整型id。具体规则为：

* id由64bit组成。
* 第1个bit（符号位）留空，只使用剩下的63位。
* 41位bit用于存放毫秒时间戳。
* 10位bit用于存放标识本台机器的device_id。
* 12位bit用于存放自增id。