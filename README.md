Last updated: 2026-12-02

# مكتبة gpxpy للغة APL

ملفات GPX. كلمات عربية للغة APL تلف حزمة Python الحقيقية `gpxpy`.

## التثبيت

```
عمار مكتبة تحميل gpxpy
```

أو من داخل مشروعك:

```apl
استورد gpxpy
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `gpxpy`، فلازم تكون متسطبة:

```
pip install gpxpy
```

## الكلمات اللي بتضيفها

**203 عنصراً عربياً** (الدوال: 191، الثوابت: 12).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جي_بي_إكس_باي_بارس` | `gpxpy.parse` | دالة |
| `جي_بي_إكس_باي_بارسير_GPX_بارسير` | `gpxpy.parser.GPXParser` | دالة |
| `جي_بي_إكس_باي_بارسير_GPX_بارسير_بارس` | `gpxpy.parser.GPXParser.parse` | دالة |
| `جي_بي_إكس_باي_بارسير_GPX_بارسير_ينيت` | `gpxpy.parser.GPXParser.init` | دالة |
| `جي_بي_إكس_باي_بارسير_ليبراري` | `gpxpy.parser.library` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX` | `gpxpy.gpx.GPX` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_أضف_ميسينج_بيانات` | `gpxpy.gpx.GPX.add_missing_data` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_أضف_ميسينج_تيميس` | `gpxpy.gpx.GPX.add_missing_times` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_أضف_ميسينج_سبيدس` | `gpxpy.gpx.GPX.add_missing_speeds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_أضف_ميسينج_يليفاتيونس` | `gpxpy.gpx.GPX.add_missing_elevations` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_أضف_يليفاتيون` | `gpxpy.gpx.GPX.add_elevation` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_إلى_كسمل` | `gpxpy.gpx.GPX.to_xml` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_احذف_وقت` | `gpxpy.gpx.GPX.remove_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_احذف_يليفاتيون` | `gpxpy.gpx.GPX.remove_elevation` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_احذف_يمبتي` | `gpxpy.gpx.GPX.remove_empty` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_ادجوست_وقت` | `gpxpy.gpx.GPX.adjust_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_استثناء` | `gpxpy.gpx.GPXException` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_باوندس` | `gpxpy.gpx.GPXBounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_باوندس_أقصى_باوندس` | `gpxpy.gpx.GPXBounds.max_bounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك` | `gpxpy.gpx.GPXTrack` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_أضف_ميسينج_بيانات` | `gpxpy.gpx.GPXTrack.add_missing_data` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_أضف_يليفاتيون` | `gpxpy.gpx.GPXTrack.add_elevation` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_احذف_وقت` | `gpxpy.gpx.GPXTrack.remove_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_احذف_يليفاتيون` | `gpxpy.gpx.GPXTrack.remove_elevation` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_احذف_يمبتي` | `gpxpy.gpx.GPXTrack.remove_empty` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_ادجوست_وقت` | `gpxpy.gpx.GPXTrack.adjust_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_اربط` | `gpxpy.gpx.GPXTrack.join` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_بوينت` | `gpxpy.gpx.GPXTrackPoint` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_بوينت_احذف_وقت` | `gpxpy.gpx.GPXTrackPoint.remove_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_بوينت_ادجوست_وقت` | `gpxpy.gpx.GPXTrackPoint.adjust_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_بوينت_سبيد_بيتوين` | `gpxpy.gpx.GPXTrackPoint.speed_between` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_بوينت_كاورس_بيتوين` | `gpxpy.gpx.GPXTrackPoint.course_between` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_بوينت_وقت_فرق` | `gpxpy.gpx.GPXTrackPoint.time_difference` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_باوندس` | `gpxpy.gpx.GPXTrack.get_bounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_بوينتس_نو` | `gpxpy.gpx.GPXTrack.get_points_no` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_دوراتيون` | `gpxpy.gpx.GPXTrack.get_duration` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_سينتير` | `gpxpy.gpx.GPXTrack.get_center` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_لوكاتيون_عند` | `gpxpy.gpx.GPXTrack.get_location_at` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_موفينج_بيانات` | `gpxpy.gpx.GPXTrack.get_moving_data` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_نيريست_لوكاتيون` | `gpxpy.gpx.GPXTrack.get_nearest_location` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_وفيل_دونهيل` | `gpxpy.gpx.GPXTrack.get_uphill_downhill` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_وقت_باوندس` | `gpxpy.gpx.GPXTrack.get_time_bounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_جلب_يليفاتيون_يكستريميس` | `gpxpy.gpx.GPXTrack.get_elevation_extremes` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_ريدوك_بوينتس` | `gpxpy.gpx.GPXTrack.reduce_points` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سموث` | `gpxpy.gpx.GPXTrack.smooth` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت` | `gpxpy.gpx.GPXTrackSegment` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_أضف_ميسينج_بيانات` | `gpxpy.gpx.GPXTrackSegment.add_missing_data` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_أضف_يليفاتيون` | `gpxpy.gpx.GPXTrackSegment.add_elevation` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_احذف_بوينت` | `gpxpy.gpx.GPXTrackSegment.remove_point` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_احذف_وقت` | `gpxpy.gpx.GPXTrackSegment.remove_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_احذف_يليفاتيون` | `gpxpy.gpx.GPXTrackSegment.remove_elevation` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_ادجوست_وقت` | `gpxpy.gpx.GPXTrackSegment.adjust_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_اربط` | `gpxpy.gpx.GPXTrackSegment.join` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_باوندس` | `gpxpy.gpx.GPXTrackSegment.get_bounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_بوينتس_نو` | `gpxpy.gpx.GPXTrackSegment.get_points_no` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_دوراتيون` | `gpxpy.gpx.GPXTrackSegment.get_duration` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_سبيد` | `gpxpy.gpx.GPXTrackSegment.get_speed` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_لوكاتيون_عند` | `gpxpy.gpx.GPXTrackSegment.get_location_at` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_موفينج_بيانات` | `gpxpy.gpx.GPXTrackSegment.get_moving_data` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_نيريست_لوكاتيون` | `gpxpy.gpx.GPXTrackSegment.get_nearest_location` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_وفيل_دونهيل` | `gpxpy.gpx.GPXTrackSegment.get_uphill_downhill` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_وقت_باوندس` | `gpxpy.gpx.GPXTrackSegment.get_time_bounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_جلب_يليفاتيون_يكستريميس` | `gpxpy.gpx.GPXTrackSegment.get_elevation_extremes` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_ريدوك_بوينتس` | `gpxpy.gpx.GPXTrackSegment.reduce_points` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_سموث` | `gpxpy.gpx.GPXTrackSegment.smooth` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_سيمبليفي` | `gpxpy.gpx.GPXTrackSegment.simplify` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_طول_2_د` | `gpxpy.gpx.GPXTrackSegment.length_2d` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_طول_3_د` | `gpxpy.gpx.GPXTrackSegment.length_3d` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_قسّم` | `gpxpy.gpx.GPXTrackSegment.split` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_كلون` | `gpxpy.gpx.GPXTrackSegment.clone` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_موف` | `gpxpy.gpx.GPXTrackSegment.move` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_والك` | `gpxpy.gpx.GPXTrackSegment.walk` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_يملك_تيميس` | `gpxpy.gpx.GPXTrackSegment.has_times` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيجمينت_يملك_يليفاتيونس` | `gpxpy.gpx.GPXTrackSegment.has_elevations` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_سيمبليفي` | `gpxpy.gpx.GPXTrack.simplify` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_طول_2_د` | `gpxpy.gpx.GPXTrack.length_2d` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_طول_3_د` | `gpxpy.gpx.GPXTrack.length_3d` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_قسّم` | `gpxpy.gpx.GPXTrack.split` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_كلون` | `gpxpy.gpx.GPXTrack.clone` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_موف` | `gpxpy.gpx.GPXTrack.move` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_والك` | `gpxpy.gpx.GPXTrack.walk` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_يملك_تيميس` | `gpxpy.gpx.GPXTrack.has_times` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_تراك_يملك_يليفاتيونس` | `gpxpy.gpx.GPXTrack.has_elevations` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_باوندس` | `gpxpy.gpx.GPX.get_bounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_بوينتس_بيانات` | `gpxpy.gpx.GPX.get_points_data` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_بوينتس_نو` | `gpxpy.gpx.GPX.get_points_no` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_تراك_بوينتس_نو` | `gpxpy.gpx.GPX.get_track_points_no` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_دوراتيون` | `gpxpy.gpx.GPX.get_duration` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_لوكاتيون_عند` | `gpxpy.gpx.GPX.get_location_at` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_موفينج_بيانات` | `gpxpy.gpx.GPX.get_moving_data` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_نيريست_لوكاتيون` | `gpxpy.gpx.GPX.get_nearest_location` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_نيريست_لوكاتيونس` | `gpxpy.gpx.GPX.get_nearest_locations` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_وفيل_دونهيل` | `gpxpy.gpx.GPX.get_uphill_downhill` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_وقت_باوندس` | `gpxpy.gpx.GPX.get_time_bounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_جلب_يليفاتيون_يكستريميس` | `gpxpy.gpx.GPX.get_elevation_extremes` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت` | `gpxpy.gpx.GPXRoute` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_احذف_وقت` | `gpxpy.gpx.GPXRoute.remove_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_احذف_يليفاتيون` | `gpxpy.gpx.GPXRoute.remove_elevation` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_ادجوست_وقت` | `gpxpy.gpx.GPXRoute.adjust_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_بوينت` | `gpxpy.gpx.GPXRoutePoint` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_بوينت_احذف_وقت` | `gpxpy.gpx.GPXRoutePoint.remove_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_بوينت_ادجوست_وقت` | `gpxpy.gpx.GPXRoutePoint.adjust_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_جلب_بوينتس_نو` | `gpxpy.gpx.GPXRoute.get_points_no` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_جلب_سينتير` | `gpxpy.gpx.GPXRoute.get_center` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_طول` | `gpxpy.gpx.GPXRoute.length` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_موف` | `gpxpy.gpx.GPXRoute.move` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_راوت_والك` | `gpxpy.gpx.GPXRoute.walk` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_ريدوك_بوينتس` | `gpxpy.gpx.GPX.reduce_points` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_ريفريش_باوندس` | `gpxpy.gpx.GPX.refresh_bounds` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_سموث` | `gpxpy.gpx.GPX.smooth` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_سيمبليفي` | `gpxpy.gpx.GPX.simplify` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_طول_2_د` | `gpxpy.gpx.GPX.length_2d` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_طول_3_د` | `gpxpy.gpx.GPX.length_3d` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_فيل_وقت_بيانات_ويث_ريجولار_ينتيرفالس` | `gpxpy.gpx.GPX.fill_time_data_with_regular_intervals` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_قسّم` | `gpxpy.gpx.GPX.split` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_كلون` | `gpxpy.gpx.GPX.clone` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_موف` | `gpxpy.gpx.GPX.move` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_والك` | `gpxpy.gpx.GPX.walk` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_ويبوينت` | `gpxpy.gpx.GPXWaypoint` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_ويبوينت_احذف_وقت` | `gpxpy.gpx.GPXWaypoint.remove_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_ويبوينت_ادجوست_وقت` | `gpxpy.gpx.GPXWaypoint.adjust_time` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_ويبوينت_جلب_أقصى_ديلوتيون_من_بريسيسيون` | `gpxpy.gpx.GPXWaypoint.get_max_dilution_of_precision` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_يملك_تيميس` | `gpxpy.gpx.GPX.has_times` | دالة |
| `جي_بي_إكس_باي_جبكس_GPX_يملك_يليفاتيونس` | `gpxpy.gpx.GPX.has_elevations` | دالة |
| `جي_بي_إكس_باي_جبكس_بوينت_بيانات` | `gpxpy.gpx.PointData` | دالة |
| `جي_بي_إكس_باي_جبكس_جبكسكسمل_سينتاكس_استثناء` | `gpxpy.gpx.GPXXMLSyntaxException` | دالة |
| `جي_بي_إكس_باي_جبكس_موفينج_بيانات` | `gpxpy.gpx.MovingData` | دالة |
| `جي_بي_إكس_باي_جبكس_مينيموم_ماكسيموم` | `gpxpy.gpx.MinimumMaximum` | دالة |
| `جي_بي_إكس_باي_جبكس_نيريست_لوكاتيون_بيانات` | `gpxpy.gpx.NearestLocationData` | دالة |
| `جي_بي_إكس_باي_جبكس_وفيل_دونهيل` | `gpxpy.gpx.UphillDownhill` | دالة |
| `جي_بي_إكس_باي_جبكس_وقت_باوندس` | `gpxpy.gpx.TimeBounds` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_فيلد` | `gpxpy.gpxfield.GPXField` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_فيلد_إلى_كسمل` | `gpxpy.gpxfield.GPXField.to_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_فيلد_فروم_كسمل` | `gpxpy.gpxfield.GPXField.from_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_فيلد_نوع_كونفيرتير` | `gpxpy.gpxfield.GPXFieldTypeConverter` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_كومبليكس_فيلد` | `gpxpy.gpxfield.GPXComplexField` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_كومبليكس_فيلد_إلى_كسمل` | `gpxpy.gpxfield.GPXComplexField.to_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_كومبليكس_فيلد_فروم_كسمل` | `gpxpy.gpxfield.GPXComplexField.from_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_يكستينسيونس_فيلد` | `gpxpy.gpxfield.GPXExtensionsField` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_يكستينسيونس_فيلد_إلى_كسمل` | `gpxpy.gpxfield.GPXExtensionsField.to_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_يكستينسيونس_فيلد_فروم_كسمل` | `gpxpy.gpxfield.GPXExtensionsField.from_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_يميل_فيلد` | `gpxpy.gpxfield.GPXEmailField` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_يميل_فيلد_إلى_كسمل` | `gpxpy.gpxfield.GPXEmailField.to_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_GPX_يميل_فيلد_فروم_كسمل` | `gpxpy.gpxfield.GPXEmailField.from_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_بارس_وقت` | `gpxpy.gpxfield.parse_time` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_جبكس_تشيك_سلوتس_اند_افتراضي_قيم` | `gpxpy.gpxfield.gpx_check_slots_and_default_values` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_جبكس_فيلدس_إلى_كسمل` | `gpxpy.gpxfield.gpx_fields_to_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_جبكس_فيلدس_فروم_كسمل` | `gpxpy.gpxfield.gpx_fields_from_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_سيمبل_TZ` | `gpxpy.gpxfield.SimpleTZ` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_سيمبل_TZ_تزنام` | `gpxpy.gpxfield.SimpleTZ.tzname` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_سيمبل_TZ_دست` | `gpxpy.gpxfield.SimpleTZ.dst` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_سيمبل_TZ_وتكوفسيت` | `gpxpy.gpxfield.SimpleTZ.utcoffset` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_صحيح_كونفيرتير` | `gpxpy.gpxfield.IntConverter` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_عشري_كونفيرتير` | `gpxpy.gpxfield.FloatConverter` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_فورمات_وقت` | `gpxpy.gpxfield.format_time` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_مجرد_GPX_فيلد` | `gpxpy.gpxfield.AbstractGPXField` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_مجرد_GPX_فيلد_إلى_كسمل` | `gpxpy.gpxfield.AbstractGPXField.to_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_مجرد_GPX_فيلد_فروم_كسمل` | `gpxpy.gpxfield.AbstractGPXField.from_xml` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_وقت_كونفيرتير` | `gpxpy.gpxfield.TimeConverter` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_وقت_كونفيرتير_إلى_نص` | `gpxpy.gpxfield.TimeConverter.to_string` | دالة |
| `جي_بي_إكس_باي_جبكسفيلد_وقت_كونفيرتير_فروم_نص` | `gpxpy.gpxfield.TimeConverter.from_string` | دالة |
| `جي_بي_إكس_باي_جبكسكسمل_اربط_جبكس` | `gpxpy.gpxxml.join_gpxs` | دالة |
| `جي_بي_إكس_باي_جبكسكسمل_قسّم_جبكس` | `gpxpy.gpxxml.split_gpxs` | دالة |
| `جي_بي_إكس_باي_جيو_جلب_سطر_يكواتيون_كويفيسينتس` | `gpxpy.geo.get_line_equation_coefficients` | دالة |
| `جي_بي_إكس_باي_جيو_جلب_كاورس` | `gpxpy.geo.get_course` | دالة |
| `جي_بي_إكس_باي_جيو_ديستانك` | `gpxpy.geo.distance` | دالة |
| `جي_بي_إكس_باي_جيو_ديستانك_فروم_سطر` | `gpxpy.geo.distance_from_line` | دالة |
| `جي_بي_إكس_باي_جيو_سيمبليفي_بوليلين` | `gpxpy.geo.simplify_polyline` | دالة |
| `جي_بي_إكس_باي_جيو_طول` | `gpxpy.geo.length` | دالة |
| `جي_بي_إكس_باي_جيو_طول_2_د` | `gpxpy.geo.length_2d` | دالة |
| `جي_بي_إكس_باي_جيو_طول_3_د` | `gpxpy.geo.length_3d` | دالة |
| `جي_بي_إكس_باي_جيو_كالكولات_أقصى_سبيد` | `gpxpy.geo.calculate_max_speed` | دالة |
| `جي_بي_إكس_باي_جيو_كالكولات_وفيل_دونهيل` | `gpxpy.geo.calculate_uphill_downhill` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون` | `gpxpy.geo.Location` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_احذف_يليفاتيون` | `gpxpy.geo.Location.remove_elevation` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_ديستانك_2_د` | `gpxpy.geo.Location.distance_2d` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_ديستانك_3_د` | `gpxpy.geo.Location.distance_3d` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_فرق` | `gpxpy.geo.LocationDelta` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_فرق_موف` | `gpxpy.geo.LocationDelta.move` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_فرق_موف_حسب_انجل_اند_ديستانك` | `gpxpy.geo.LocationDelta.move_by_angle_and_distance` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_فرق_موف_حسب_لات_لون_ديف` | `gpxpy.geo.LocationDelta.move_by_lat_lon_diff` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_موف` | `gpxpy.geo.Location.move` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_يليفاتيون_انجل` | `gpxpy.geo.Location.elevation_angle` | دالة |
| `جي_بي_إكس_باي_جيو_لوكاتيون_يملك_يليفاتيون` | `gpxpy.geo.Location.has_elevation` | دالة |
| `جي_بي_إكس_باي_جيو_هافيرسين_ديستانك` | `gpxpy.geo.haversine_distance` | دالة |
| `جي_بي_إكس_باي_جيو_يليفاتيون_انجل` | `gpxpy.geo.elevation_angle` | دالة |
| `جي_بي_إكس_باي_وتيلس_إجمالي_ثوانٍ` | `gpxpy.utils.total_seconds` | دالة |
| `جي_بي_إكس_باي_وتيلس_إلى_رقم` | `gpxpy.utils.to_number` | دالة |
| `جي_بي_إكس_باي_وتيلس_إلى_كسمل` | `gpxpy.utils.to_xml` | دالة |
| `جي_بي_إكس_باي_وتيلس_ماك_نص` | `gpxpy.utils.make_str` | دالة |
| `جي_بي_إكس_باي_وتيلس_يس_نوميريك` | `gpxpy.utils.is_numeric` | دالة |
| `جي_بي_إكس_باي_جبكس_DATE_فورمات` | `gpxpy.gpx.DATE_FORMAT` | ثابت |
| `جي_بي_إكس_باي_جبكس_TYPE_تشيكينج` | `gpxpy.gpx.TYPE_CHECKING` | ثابت |
| `جي_بي_إكس_باي_جبكس_افتراضي_ستوبيد_SPEED_ثريشولد` | `gpxpy.gpx.DEFAULT_STOPPED_SPEED_THRESHOLD` | ثابت |
| `جي_بي_إكس_باي_جبكس_يجنور_TOP_SPEED_بيرسينتيليس` | `gpxpy.gpx.IGNORE_TOP_SPEED_PERCENTILES` | ثابت |
| `جي_بي_إكس_باي_جبكسفيلد_TYPE_تشيكينج` | `gpxpy.gpxfield.TYPE_CHECKING` | ثابت |
| `جي_بي_إكس_باي_جيو_EARTH_راديوس` | `gpxpy.geo.EARTH_RADIUS` | ثابت |
| `جي_بي_إكس_باي_جيو_ONE_ديجري` | `gpxpy.geo.ONE_DEGREE` | ثابت |
| `جي_بي_إكس_باي_جيو_TYPE_تشيكينج` | `gpxpy.geo.TYPE_CHECKING` | ثابت |
| `جي_بي_إكس_باي_جيو_لوكاتيون_فرق_EAST` | `gpxpy.geo.LocationDelta.EAST` | ثابت |
| `جي_بي_إكس_باي_جيو_لوكاتيون_فرق_NORTH` | `gpxpy.geo.LocationDelta.NORTH` | ثابت |
| `جي_بي_إكس_باي_جيو_لوكاتيون_فرق_SOUTH` | `gpxpy.geo.LocationDelta.SOUTH` | ثابت |
| `جي_بي_إكس_باي_جيو_لوكاتيون_فرق_WEST` | `gpxpy.geo.LocationDelta.WEST` | ثابت |
