# Front

```bash
WID=<witness_id_to_reset>
DATA_FOLDER=/data/mediafiles/similarity
find $DATA_FOLDER -mindepth 1 -maxdepth 1 -type d \( -name "$WID-*" -o -name "*-$WID" -o -name "wit${WID}_*" -o -name "*-wit${WID}_*" \) -exec rm -rf {} +
```

# API

```
WID=<witness_id_to_reset>
DATA_FOLDER=/media/discover

DATASETS=$(grep -lE "\"uid\": ?\"($WID|wit${WID}_[^\"]*)\"" $DATA_FOLDER/shared/datasets/*/info.json | xargs -r -n1 dirname | xargs -r -n1 basename)

find $DATA_FOLDER/similarity -type f \( -name "*-$WID-*.json" -o -name "*-$WID.json" -o -name "*wit${WID}_*" \) -delete
for d in $DATASETS; do
  find $DATA_FOLDER/similarity -type f -name "$d-scores.json" -delete
  rm -rf "$DATA_FOLDER/shared/datasets/$d"
done
rm -rf $DATA_FOLDER/shared/documents/*/$WID $DATA_FOLDER/shared/documents/*/wit${WID}_*
```
