Discussion of ideas:

Three different ways we would possibly want the data
- Word level language model, i.e. data is a tensor of [batch size, n words]
- Character level language model, i.e. data is a tensor of [batch size, n words, n chars]
- Both, i.e. data is a tuple of ([batch size, n words], [batch size, n words, n chars]) 