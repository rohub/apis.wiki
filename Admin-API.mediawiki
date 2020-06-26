__TOC__

== accesscontrol/synchronize/==
Checks if data of the Resource Object is valid and there is no inconsictencies in it.

== solr/reindex/ ==
Forces regeneration of SolR index.

<pre>
curl -v -X POST -H "Authorization: Bearer d2ZhZG1pbjp3ZmFkbWluISEh" http://sandbox.rohub.org/rodl/admin/solr/reindex/
</pre>

== monitor/all ==
Reschedules all monitoring jobs.

== force-delete ==
In case of any problems with deleting ROs in standard mode it is possible to force deleting using admin privileges. Authorized admin user can delete one or more Resource Objects.

<pre>
curl -v -X POST -H 'Authorization: Bearer d2ZhZG1pbjp3ZmFkbWluISEh' -H 'Content-Type: text/uri-list' -d '@list1' http://sandbox.rohub.org/rodl/admin/force-delete
</pre>

<pre>
curl -v -X POST -H 'Authorization: Bearer d2ZhZG1pbjp3ZmFkbWluISEh' -H 'Content-Type: text/uri-list' -d '@/Users/rap/Downloads/resources-for-testing-curl-rohub/list1' http://sandbox.rohub.org/rodl/admin/force-delete
python /Users/rap/Downloads/resources-for-testing-curl-rohub/force-delete-rohub.py 
</pre>

Working with /Users/rap/Downloads/resources-for-testing-curl-rohub/list2.txt deletes multiple Resource Objects.

<pre>
curl -v -X POST -H 'Authorization: Bearer d2ZhZG1pbjp3ZmFkbWluISEh' -H 'Content-Type: text/uri-list' -d '@/Users/rap/Downloads/resources-for-testing-curl-rohub/list1' http://beta.rohub.org/rodl-sandbox/admin/force-delete
</pre>


== preservation/id/synchronize ==
????

== service/enrichment/ ==
Calls external service which assigns metadata to the Resource Object.

<pre>
curl -v -X POST -H "Authorization: Bearer cm9kbGNsaWVudDpnd2IzYWtDR1lJYw==" http://beta.rohub.org/rodl-sandbox/service/enrichment/?ro=http://beta.rohub.org/rodl-sandbox/ROs/LandMonitoring_Change_Detecting/
</pre>

<pre>
curl -v -X POST -H "Authorization: Bearer cm9kbGNsaWVudDpnd2IzYWtDR1lJYw==" http://beta.rohub.org/rodl-sandbox/service/enrichment/?ro=http://beta.rohub.org/rodl-sandbox/ROs/LMCD/
</pre>

== service/callback/ ==
<pre>
curl -v -X POST -H "Content-Type: text/plain" -H "Authorization: Bearer ZW5yaWNobWVudDpIODZjMzV3eWdDRHZ1Zw==" --data-asci "this is an example annotation"  http://beta.rohub.org/rodl-sandbox/service/callback?nonce=3f4f0f40-4714-4a81-adc0-787c784340f3
</pre>

== service/test/ ==
????

== service/solr/ ==
Forces regeneration of SolR index data for specified Resource Object.

<pre>
curl -v -X POST -H "Authorization: Bearer ZXNiOmF5WjNTd2tuU1FiNg==" http://sandbox.rohub.org/rodl/service/solr/reindex-ro/?ro=http://sandbox.rohub.org/rodl/ROs/VSM_TAV_Etna_1993_97/
</pre>

== sparql/ ==
Provides possibility of execution a spaqrl query. 
<pre>
curl -v -X POST http://beta.rohub.org/rodl-sandbox/sparql/ -d query="describe <http://beta.rohub.org/rodl-sandbox/ROs/ra-1/>"
</pre>

<pre>
curl -v -X POST -H "Accept: application/rdf+xml" http://beta.rohub.org/rodl-sandbox/sparql/ \
-d query="\
select * where { \
<http://beta.rohub.org/rodl-sandbox/ROs/ra-1/> ?p ?o \
}"
</pre>