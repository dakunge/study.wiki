# 删除重复的数据（代替老版本 dropDups）

db.recordings.aggregate([     { "$group": {         "_id": { "uid": "$uid", "url": "$url" },         "dups": { "$push": "$_id" },         "count": { "$sum": 1 }     }},     { "$match": { "count": { "$gt": 1 } }} ]).forEach(function(doc) {     doc.dups.shift();     db.recordings.remove({ "_id": {"$in": doc.dups }}); });