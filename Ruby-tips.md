
## singleton object
クラスメソッドのみを利用するクラスは代わりにこう書く
```ruby
class << Single = Object.new
  def public_method
    private_method
  end

private
  def private_method
    puts 'called'
  end
end

Single.public_method #=> called
```


