# Obj model type settings

Obj model type settings return the class for a given model from the Rails application. One use case of this is testing out two different implementations of a similar model either to compare their performance or to make a safe refactor.

```ruby
class ArticlesController < ApplicationController
  def index
    Sail::Setting.get(:model_for_articles).where(author: "John")
  end
end
```
