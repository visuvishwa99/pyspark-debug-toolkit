<!-- ```bash
docker images | grep glue #check for image
docker system prune
docker system prune --volumes
docker builder prune
``` -->


```bash
# pull this image from Docker "https://hub.docker.com/layers/amazon/aws-glue-libs/"
docker pull public.ecr.aws/glue/aws-glue-libs:glue_libs_4.0.0_image_01
```


```bash
# for linux / inside docker
docker run -itd \
    --name glue_jupyter_v2 \
    -p 8888:8888 \
    -p 4040:4040 \
    -v "/home/your_user/local/<folder_name>:/home/glue_user/workspace/jupyter_workspace" \
    -v "/home/your_user/.aws:/home/glue_user/.aws:ro" \
    -e DISABLE_SSL=true \
    public.ecr.aws/glue/aws-glue-libs:glue_libs_4.0.0_image_01 \
    /home/glue_user/jupyter/jupyter_start.sh \
    --NotebookApp.token='' \
    --NotebookApp.password=''
```

```bash
# windows (vscode)
docker run -itd \
    --name glue_jupyter_v2 \
    -p 8888:8888 \
    -p 4040:4040 \
    -v "C:/local/<folder_name>://home/glue_user/workspace/jupyter_workspace" \
    -v "C:/Users/<your_username>/.aws://home/glue_user/.aws:ro" \
    -e DISABLE_SSL=true \
    public.ecr.aws/glue/aws-glue-libs:glue_libs_4.0.0_image_01 \
    //home/glue_user/jupyter/jupyter_start.sh \
    --NotebookApp.token='' \
    --NotebookApp.password=''
```



browser: 
1.  Open [http://localhost:8888]( http://localhost:8888) 
2.  open to "jupyter_workspace" folder.
3.  Open "<notebook_name>.ipynb" and run

FOR  VS Code 
1.  Open "<notebook_name>.ipynb" in VS Code.
2.  Enter "http://127.0.0.1:8888".
3.  Select  pyspark / Python 3

Spark jobs in real-time at [http://localhost:4040](http://localhost:4040).

---
