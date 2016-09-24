1.  删除重复的数据（代替老版本 dropDups）
```
db.recordings.aggregate([{ "$group": {"_id": { "uid": "$uid", "url": "$url" }, "dups": { "$push": "$_id" },     "count": { "$sum": 1 }}}, { "$match": { "count": { "$gt": 1 } }} ]).forEach(function(doc) {doc.dups.shift();     db.recordings.remove({ "_id": {"$in": doc.dups }}); });
```

2. 为已存在的表添加新字段
```
db.versions.update({},{$set:{project:"mobile"}}, false, true)
```

3. 修改表字段类型
```
db.pbplayrecords.find({"meta.id":{$type:18}}).forEach(function(obj) {obj.meta.id = new NumberInt(obj.meta.id);db.pbplayrecords.save(obj);});
```