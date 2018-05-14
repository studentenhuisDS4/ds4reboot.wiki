[Adding columns](https://stackoverflow.com/questions/30465013/django-group-by-hour)

[Aggregated column](https://docs.djangoproject.com/en/dev/topics/db/aggregation/#interaction-with-default-ordering-or-order-by) -> GroupBy SQL variant with `.values(...). aggregate(...)`

<pre>
beer_logs = beer_logs \
    .extra(select={'turf_time': 'date( turf_time )'}) \
    .extra({"hour": "date_part(\'hour\', \"turf_time\")"}) \
    .values('turf_time', 'hour', 'turf_type', 'turf_to') \
    .annotate(turf_count=Sum('turf_count')) \
    .order_by('-turf_time') \
    .order_by('-hour')
</pre>