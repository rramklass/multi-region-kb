Add files via upload
Use approach like I did in the attached notebook which is:
a.	Create 1st session in Canadian region and use Retrieve API to fetch context from KB in Canada
b.	Create 2nd session in US region and use Converse (you can use Invoke as well) to leverage the context from above with the Nova CRIS endpoint
c.	Then when Nova (or whichever in-region model you are waiting for) is available in CA, then continue as usual.
d.	This approach does not require recreating KB is US region
