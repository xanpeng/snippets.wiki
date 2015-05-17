# python

\_\_getattr\_\_ vs getattr(): 

- 前者attribute不存在时被调用，\_\_getattribute\_\_总被调用
- http://stackoverflow.com/questions/1944625/what-is-the-relationship-between-getattr-and-getattr
- http://stackoverflow.com/questions/4295678/understanding-the-difference-between-getattr-and-getattribute

使用\_\_getattribute\_\_时需注意避免错误：maximum recursion depth exceeded in cmp。

```python
  def __getattribute__(self, item):
        if item == 'id':
            return self.hex_id(object.__getattribute__(self, item))
        elif item == 'fmt':
            return self.Format.to_str(object.__getattribute__(self, item))
        elif item == 'flag':
            return self.Flag.to_str(object.__getattribute__(self, item))
        else:
            return object.__getattribute__(self, item)
```