## 12 August

Hi Gemma, my _do_ list this week end:
* I continue to document MrMime, you can see the documentation at this link: http://oklm-wsh.github.io/MrMime/ (not very exciting)
* I started a new prototype for `ocaml-git`, the name is `sirodepac`, you can see the reopository at this link: https://github.com/dinosaure/sirodepac
* For the `sirodepac`, the goal is to created a non-blocking encoder/decoder. So, Thomas follows the project and it's works for the moment despite some little bugs.

 GitHub
dinosaure/sirodepac
sirodepac - Pack file encoder/decoder in OCaml 

## 5 August

* I talked with Christophe about the optimization, I have not yet advised Jeremy about the benchmark but I keep this thing when Jeremy will try to optimize Decompress

* I move Decompress to `topkg` because Anil wanted a Dockerfile inside the project

* Richard retested MrMime and I fixed some bugs and optimized some computations. Now, we compute 180 mails per second and MrMime fails on 500 emails with 815 000 emails :slightly_smiling_face: ! So it's not bad, we will fix the rest with Richard when he comes back

* I fixed a little bug for Qi Li on the Xen librairie

* I continue to document MrMime

* And I looked inside `ocaml-git` to understand where I need to start but I does not do revelant something for the moment.

## 29th July

I just improve (again!) the interface of MrMime:

* So the design of the API is approved by Daniel :slightly_smiling_face:, I wait a feedback of Richard to know if we will release a new version or not

* After, I did go to docker to meet Thomas and prepare a TODO list for `ocaml-git`. Now, I have a clear idea to what I need to do for this project.

Not a big week so, but a good week to clarify some points about MrMime and `ocaml-git`.

## 22nd July

* So I finished to fix some bugs with Decompress, so we have a stable version after many optimization. As I explained, we don't have a big improvement on the performance but Jeremy will take the relay
* After Richard focused me on a performance problem in MrMime, so I just ​_fixed_​ the bug. It's a technical point bug I wait Richard to launch an other test
* I started a little library to see any differences between an email before and after decoding/encoding, I think, I will finish this mini-project this week-end - and may be it's a useful project for `irmin`

## 18th July

* I push my big change to MrMime, so Richard launched a test with ~18 000 emails and all emails are ok (we catch no error).

* We find a performance problem (with the multipart and the quoted-printable encoding) but it's a specific problem (so when I have a time, I will fix this problem)

* But, overall, MrMime is more faster (it's the result of improvement of internal buffer)

* After, I worked on Decompress and I defunctorized the project, I optimized the translation between op-code and character and I avoided some closures allocations, but, with all this point, with Jeremy, we can't notice any imrpovement :disappointed:

* So, I will try a _deforestation_ of Decompress and we will see if we have a good result

* For the hackaton, I worked on Decompress, but, as I said, no big change and just some experimentals modifications.

For the next week, I will start to fix some bug in `ocaml-git` as Richard advised me. Voilà!

## 11th July

* I defunctorize Decompress, so the API is more simply and I won 2 Mb/s for the inflate but I losted 2 Mb/s for the deflate

* Now decompress use `memcpy` function instead `memmove` (standard function used by OCaml), it's a technical aspect but a big technical point about the portability on Decompress (on Xen architecture specifically). So, I talk about that with Jeremy and we think we have no problem and may be it's a good change to improve the performance of Decompress

* I used a project from LexiFy, landmarks (Thomas advised me to use that), and SpacTtime from Mark to find the bottleneck in Decompress and I found this Friday. I have an idea to optimize Decompress (again and again) but I think, we found the the big problem about the performance in Decompress (and it converges with Jeremy's idea)

* I continue to work to MrMime but it's just about the 

## 4th July

I forget my _do_ list again :d
* I continue to improve the interface of MrMime
* I succeed to use the interface of david (it's the same of `angstorm` project) - now, the user can produce its parser
* I find some littles regressions with my big test (my 2000 emails) - I will fix that
* We can use the bigstring instead the string module now (so, possibly, we can improve the performance - but I need some tests about that)
* I continue to documente the project and after we can have a release of MrMime :slightly_smiling_face:

For this week, I will work on Decompress (as Richard advise me) about the performance, I already a PoC from zlib so I will test it.

I think I continue to work the morning on MrMime (because is just some fixes) and after I work on Decompress.

## 22nd June

* I continue to optimize MrMime and I will use the Bigstring (which is more faster than the String module) with my RingBuffer

* I finished to implement the interface (recommended by david) of my parser combinator (it is the same interface as the angstorm library from seliopou but with a different backend - as you know I use a ring-buffer)

So I continue the large background work on MrMime and keep the stability (and avoid any regression) with my unit tests. So, nothing impressive but needed to concurrent any other implementation of email :)

## 18th June

So I did some technical updates in MrMime:

* First, I added an abstraction about the operating system (Windows and Unix)

* I reorganized the project to produce a good low-level API to manipulate an email

* I finished, as you know, the encoder (and I can produce an email now)

* I optimized the Base64 and the QuotedPrintable decoder (with `tailcall` optimization)

* I finished the pretty-printing of an email

* I fixed some little bugs between the encoder and the decoder

* And I added the support of UTF-8 with the `uutf`software by daniel - now, I have only 3 errors with 2000 mails (so ~0.15% fails - so MrMime is more resilient)

* I talked with daniel about the API and the support of UTF-8 (because an email can have many encoding data) and the main thing is to normalize the email on one encoding, the UTF-8. But, for that, I need another software to normalize any encoding to UTF-8 (daniel told me who will do)

May be, the next week, I will start the SMTP protocol with the unikernel

## 10th June

* So I focused this week on my abstract for the ICFP (so Richard corrected the paper and I have sent Friday)

* I continue to implement the _pretty-printer_ of MrMime (I implemented without regresssion with my unit test)

* I start to look S/MIME (secure mail) - so may be I will implement with `ocaml-tls` the secure mail one time

## 4th June

About my update:

* I optimized the Base64 decoder but MrMime is slow with QuotedPrintable (but I have an idea to fix that)

* MrMime is more resilient with bad email (like an email without `From`and `Date`information)

* I fixed some little bug (infinite loop, order of meta-data, multipart inception, unstructured data, and raised exception)

* I retrieved a regression with my test (so, I have a good tests suit :slightly_smiling_face: ) and I fixed this regression - it's a specific problem with a wrong example from the standard RFC 822

* I started the implementation of pretty-printing, so I continue the prototype (I am inspired by the Format module from OCaml standard lib to respect the 80 characters rules)

* I will use an archive from the caml-list (from daniel) to have a good tests suit about the parsing of email (it's a huge example about the old/bad emails)

So this week, it's just some fixes and a minimal prototype about the pretty-printing :s

## 27th May

I update MrMime with a new program `maildir`. You can execute this program with `./maildir -p /path/to/your/mails/ -n LF `if the newline of your email is LF character (and it's probably your case with mac osx). I retrieve two difficulties about the parsing:

* the difficulty to predict the end of the email - so may be you catch an infinite loop when you scan your emails

* the latency with Base64 and QuotedPrintable decoder (because, for each character, we need to try the boundary parser to stop the decoder)

So you can use the project on two way. The first way is to use `maildir `binary. But if you catch a infinite loop for example (or a weird exception), you can try with a specific email with `utop -init test.ml `(the second way). At this moment, you can compile the project with debug information (with `./configure --enable-trace` and `make install`) and see where MrMime fails. The parsing is resilient with the malformed header. So now, I will implement the pretty-printing of email and prove if the parsing and pretty-printing is bijective (just to be on the safe side).

(you need to configure the project with `--enable-tests`to get the `maildir`binary :wink: )

## 20th May

* I fix some little bug with MrMime and the "real world" email

* Firstly, I use a script with fetchmail program to download my email

* But, I implemented a library to communicate with my GMail (with the
POP3 protocol), you can see the project:
https://github.com/oklm-wsh/Jackson (it's a little project, and it
just a prototype to test MrMime)

* So I continue to fix MrMime with the real world and automatize the
test suit :slightly_smiling_face:

* At the same time, I look sessions type and GADT in OCaml to create a
tool to describe a protocol (like POP3 or SMTP) with GADT (so a typed
protocol), may be if I have a good result with GADT (because it's very
complex), I use that for Jackson and for the implementation of SMTP

So not specifically productive but, step by step, I have a little
prototype to communicate with GMail (or another service) and a
resilient implementation of email :slightly_smiling_face:

GitHub
oklm-wsh/Jackson

## 13th May

* as you know, I release Syndic 1.5 with ptime to compile in MirageOS.
Hannes merged this change in Canopy

* I optimize Decompress and I won 4 MB/s in Inflate

* Jeremy Yallop send me a snippet for Decompress to win 2 MB/s (I
don't try this snippet yet but it is my TODO)

* I came back to MrMime and fixed little bug in multipart parsing

* I reorganized MrMime to have a better interface

* I tried to use ocaml-imap to communicate with my GMail and it's work fine

* But I'm focus on the test of parsing now so I think the next, I will
do just a many test to prove the maturity of MrMime (I already start)

* May be I cook some cookies tomorrow for Monday :)

## 29th April

My todo list :simple_smile: :  
* I fix some bug with parsing of email and header  
* I implemented the RFC 5321 (to have a literal domain in an email) and use `Ipaddr` library for this part  
* I implemented the validator website (http://oklm-wsh.github.io/Validator/validator.html) with some tests of email  
* I implemented the header fields from RFC 2045  
* I attack the implementation of RFC 2046 (a multipart email)  
* I implemented a PPX to inject an IANA database in MrMime project (and I talked about that with Rudy for an integrate of that in Cohttp maybe)  

I talked with Richard and I think I will avoid the implementation of RFC 3798 (to permit a long parameter in a `Content-Type` field) and move fast to the implementation in a unikernel when I finish the multipart. So I think it is the last last RFC (to much RFC ...).

## 22nd April

So, I fix the bug :) ! My to-do for the week is:  
* a robust implementation of email (I check with a complete suit test from another implementation in PHP and JavaScript)  
* a robust implementation of meta-data of email (the header of email),  it's compliant with old and new standard - 822, 2822 and 5322)  
* a begin implementation of multipart email (I implemented Base64 and QuotedPrintable compute for encoded data)  
* implementation of inline encoded data (compliant with the standard 2047)  

You can see all at: https://github.com/oklm-wsh/MrMime