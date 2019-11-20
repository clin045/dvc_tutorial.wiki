```
dvc add src_data
```
```
dvc run -f sphere_maker.dvc \
    -d simple_ttest.ipynb \
    -d ./tutorial_coords.csv \
    -o ./data/spheres \
    jupyter nbconvert sphere_maker.ipynb --execute --inplace --clear-output --ExecutePreprocessor.timeout=None
```
```
dvc run -f func_conn.dvc \
    -d ./data/spheres/ \
    -o ./data/sphere_conn \
    sh functional_connectivity.sh
```
```
dvc run -f ttest.dvc \
    -d simple_ttest.ipynb \
    -d ./data/sphere_conn \
    -d ./src_data \
    -o ./palm_config \
    -o ./palm_output \
    jupyter nbconvert simple_ttest.ipynb --execute --inplace --clear-output --ExecutePreprocessor.timeout=None
```