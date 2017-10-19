

# Module elb #
* [Description](#description)
* [Data Types](#types)
* [Function Index](#index)
* [Function Details](#functions)



### <a name="Basic_Load_Balancer">Basic Load Balancer</a> ###

Create workers and Round Robin messages to them.

__Authors:__ Pierre Defebvre.

<a name="types"></a>

## Data Types ##




### <a name="type-server_ref">server_ref()</a> ###


<pre><code>
server_ref() = atom() | {atom(), atom()} | {global, atom()} | {via, atom(), atom()} | pid()
</code></pre>

<a name="index"></a>

## Function Index ##


<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#broadcast-2">broadcast/2</a></td><td>
Broadcast message workers.</td></tr><tr><td valign="top"><a href="#call-2">call/2</a></td><td>
Send message to worker <code>{Message, From}</code> with expectation for reponse from Worker.</td></tr><tr><td valign="top"><a href="#cast-2">cast/2</a></td><td>
Send async message to worker.</td></tr><tr><td valign="top"><a href="#code_change-3">code_change/3</a></td><td></td></tr><tr><td valign="top"><a href="#get_workers-1">get_workers/1</a></td><td>
Return list of workers.</td></tr><tr><td valign="top"><a href="#handle_call-3">handle_call/3</a></td><td></td></tr><tr><td valign="top"><a href="#handle_cast-2">handle_cast/2</a></td><td></td></tr><tr><td valign="top"><a href="#handle_info-2">handle_info/2</a></td><td></td></tr><tr><td valign="top"><a href="#init-1">init/1</a></td><td></td></tr><tr><td valign="top"><a href="#reply-2">reply/2</a></td><td>
Abstract <code>gen_server:reply</code></td></tr><tr><td valign="top"><a href="#start-1">start/1</a></td><td></td></tr><tr><td valign="top"><a href="#start_link-1">start_link/1</a></td><td></td></tr><tr><td valign="top"><a href="#stop-1">stop/1</a></td><td></td></tr><tr><td valign="top"><a href="#subscribe-1">subscribe/1</a></td><td>
Add <code>self()</code> to worker pool.</td></tr><tr><td valign="top"><a href="#subscribe-2">subscribe/2</a></td><td>
Add <code>pid()</code> to worker pool.</td></tr><tr><td valign="top"><a href="#terminate-2">terminate/2</a></td><td></td></tr><tr><td valign="top"><a href="#unsubscribe-1">unsubscribe/1</a></td><td>
Remove <code>self()</code> from worker pool.</td></tr><tr><td valign="top"><a href="#unsubscribe-2">unsubscribe/2</a></td><td>
Remove <code>pid()</code> from worker pool.</td></tr></table>


<a name="functions"></a>

## Function Details ##

<a name="broadcast-2"></a>

### broadcast/2 ###

<pre><code>
broadcast(Server::<a href="#type-server_ref">server_ref()</a>, Message::any()) -&gt; ok
</code></pre>
<br />

Broadcast message workers

<a name="call-2"></a>

### call/2 ###

<pre><code>
call(Server::<a href="#type-server_ref">server_ref()</a>, Message::any()) -&gt; any()
</code></pre>
<br />

Send message to worker `{Message, From}` with expectation for reponse from Worker.
Worker should reply via `elb:reply(From, Reply)`

<a name="cast-2"></a>

### cast/2 ###

<pre><code>
cast(Server::<a href="#type-server_ref">server_ref()</a>, Message::any()) -&gt; ok
</code></pre>
<br />

Send async message to worker

<a name="code_change-3"></a>

### code_change/3 ###

`code_change(OldVsn, State, Extra) -> any()`

<a name="get_workers-1"></a>

### get_workers/1 ###

<pre><code>
get_workers(Server::<a href="#type-server_ref">server_ref()</a>) -&gt; {ok, [pid(), ...]}
</code></pre>
<br />

Return list of workers

<a name="handle_call-3"></a>

### handle_call/3 ###

`handle_call(Msg, From, State) -> any()`

<a name="handle_cast-2"></a>

### handle_cast/2 ###

`handle_cast(Msg, State) -> any()`

<a name="handle_info-2"></a>

### handle_info/2 ###

`handle_info(Msg, State) -> any()`

<a name="init-1"></a>

### init/1 ###

`init(Args) -> any()`

<a name="reply-2"></a>

### reply/2 ###

<pre><code>
reply(From::{pid(), reference()}, Message::any()) -&gt; any()
</code></pre>
<br />

Abstract `gen_server:reply`

<a name="start-1"></a>

### start/1 ###

<pre><code>
start(Args::list()) -&gt; {ok, pid()} | ignore | {error, any()}
</code></pre>
<br />

<a name="start_link-1"></a>

### start_link/1 ###

<pre><code>
start_link(Args::list()) -&gt; {ok, pid()} | ignore | {error, any()}
</code></pre>
<br />

<a name="stop-1"></a>

### stop/1 ###

<pre><code>
stop(Server::<a href="#type-server_ref">server_ref()</a>) -&gt; ok
</code></pre>
<br />

<a name="subscribe-1"></a>

### subscribe/1 ###

<pre><code>
subscribe(Server::<a href="#type-server_ref">server_ref()</a>) -&gt; ok
</code></pre>
<br />

Add `self()` to worker pool

<a name="subscribe-2"></a>

### subscribe/2 ###

<pre><code>
subscribe(Server::<a href="#type-server_ref">server_ref()</a>, PID::pid()) -&gt; ok
</code></pre>
<br />

Add `pid()` to worker pool

<a name="terminate-2"></a>

### terminate/2 ###

`terminate(Reason, State) -> any()`

<a name="unsubscribe-1"></a>

### unsubscribe/1 ###

<pre><code>
unsubscribe(Server::<a href="#type-server_ref">server_ref()</a>) -&gt; ok
</code></pre>
<br />

Remove `self()` from worker pool

<a name="unsubscribe-2"></a>

### unsubscribe/2 ###

<pre><code>
unsubscribe(Server::<a href="#type-server_ref">server_ref()</a>, PID::pid()) -&gt; ok
</code></pre>
<br />

Remove `pid()` from worker pool
