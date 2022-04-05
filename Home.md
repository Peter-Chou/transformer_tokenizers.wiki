# Guide of transformer tokenizers

## BERT tokenizer

``` c++
tokenizers::BertTokenizer::Options options{};
options.vocab_file = /bert/vocab/file/path;
std::unique_ptr<BertTokenizer> tokenizer = tokenizers::BertTokenizer::CreateBertTokenizer(options);

std::vector<std::string> texts = {"bert tokenizer", "gpt tokenizer"};
int max_length =512;
std::vector<EncodeOutput> batch_outputs = tokenizer->BatchEncode(&texts, nullptr, max_length);
```
