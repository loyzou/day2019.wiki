# 使用Collections返回emptyList时注意事项

## 对于返回的emptyList的接收对象，是不允许修改的。如果有修改会产生异常，如下
`Exception in thread "main" java.lang.UnsupportedOperationException`