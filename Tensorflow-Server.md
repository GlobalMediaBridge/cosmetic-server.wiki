https://yjucho1.github.io/tensorflow/tensorflow-serving/
https://www.tensorflow.org/guide/saved_model

텐서플로우로 작성된 모델을 저장

```
nohup tensorflow_model_server \
  --rest_api_port=8501 \
  --model_name=mobilenet \
  --model_base_path="/tmp/mobilenet" >server.log 2>&1
```

```
$ tensorflow_model_server \
 --model_base_path=/keras-and-tensorflow-serving/my_image_classifier \
 --rest_api_port=9000 --model_name=ImageClassifier
```