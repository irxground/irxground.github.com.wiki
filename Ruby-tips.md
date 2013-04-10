## singleton object
クラスメソッドのみを利用するクラスは代わりにこう書く。
あとは`include`されない、`private`があるなど、普通のオブジェクトのように使えるため。

before:
```ruby
module Single
  def self.public_method
    # ...
  end
end
```

after:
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

