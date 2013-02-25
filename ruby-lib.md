## Enumerator
```ruby
def alphabet
  return Enumerator.new(self, __method__) unless block_given?
  yield 'a'
  yield 'b'
  # ...
end
```

## Hash
```ruby
{a: 1, b: 2, c: 3}.fetch(:a) #=> 1
{a: 1, b: 2, c: 3}.fetch(:d) # error
```
```ruby
{a: 1, b: 2, c: 3}.values_at(:a, :c, :x) #=> [1, 3, nil]
```
```ruby
{a: 1, b: 2, c: 3}.except(:a, :c) #=> {b: 2}
{a: 1, b: 2, c: 3}.except(:b, :x) #=> {a: 1, c: 3}
```
```ruby
h = {a: 1, b: 2, c: 3}
h.extract!(:a, :b) # => {a: 1, b: 2}
h                  # => {c: 3}
```
```ruby
{a: 1, b: 2, c: 3}.slice(:a, :c) #=> {a: 1, b: 2}
```



