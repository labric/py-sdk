# Reference
## instruments
<details><summary><code>client.instruments.<a href="src/labric/instruments/client.py">get_device_status_history</a>(...) -> DeviceStatusHistorySchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an instrument's device status history.

Returns the current status of the instrument's paired device and the periods
it was online, offline, or in error, trimmed to the range and oldest first.
Gaps between the device's reports are returned as offline periods. If the
device first reported inside the range, the periods start at that report and
first_reported_at gives its time. Otherwise first_reported_at is null. If the
device did not report before end_time, the history has no periods. An online
period with is_watching false means Sync was running but not watching a
folder, so it uploaded no files. Null means Sync did not report it.
current_status gives the status now and when it began, or is null if the
device has never reported; it is offline since the last heartbeat once the
device stops sending heartbeats. Use it to answer questions about connectivity
or to reason over it, such as counting disconnections, comparing instruments,
or lining up offline periods with runs. Times are ISO 8601 with a UTC offset.
end_time defaults to and is capped at now, and start_time defaults to 7 days
before end_time. A range with more than 200 periods returns the most recent
200. The "notes" field flags when the range was adjusted, e.g. because the end
was capped at now or earlier periods were dropped.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.instruments.get_device_status_history(
    instrument_id="instrument_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**instrument_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `typing.Optional[datetime.datetime]` 
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `typing.Optional[datetime.datetime]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## files
<details><summary><code>client.files.<a href="src/labric/files/client.py">list</a>(...) -> typing.List[FileInfoSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List source data files available for parser development.

Returns the org's uploaded files, newest first.
Filter by instrument_id, comma-separated file extensions (e.g. "csv,txt"),
or a query whose space-separated terms must all appear in the file path,
ignoring case. Use get_file_content to inspect a file's raw contents.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.files.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**instrument_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**extensions:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/labric/files/client.py">upload</a>(...) -> FileUploadSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload a file in one multipart/form-data request.

Request bodies over 4.5 MB are rejected at the platform edge before they
reach this route. For larger files, create an upload URL and PUT the bytes
to it instead; the SDK's files.upload() does that for files of any size.
The [Upload files](https://docs.labric.co/upload-files) guide walks
through both flows.

At least one of job_execution_id and instrument_id is required, except
in a job script, whose uploads default to the running job's execution.
Pass a job_execution_id for an artifact of a job execution, which also
records provenance linking the file to that execution, and pass an
instrument_id for data captured off-platform by an instrument the Sync app
cannot reach, which attaches the file to that instrument so instrument
triggers and parsers pick it up. Nothing can be uploaded under a parser
job's execution.

An upload to an instrument path that holds an API-uploaded file replaces
that file's contents. Triggers and parsers are notified again unless the
contents are unchanged. A path the Sync app uploaded returns a 409.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.files.upload(
    file="example_file",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file:** `core.File` 
    
</dd>
</dl>

<dl>
<dd>

**job_execution_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**instrument_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/labric/files/client.py">create_upload_url</a>(...) -> FileUploadUrlSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start an upload that sends the file bytes straight to storage.

Creates the file record and returns a signed URL that accepts the bytes as
the body of an HTTP PUT for the next 15 minutes. Send exactly the returned
headers on the PUT and no Authorization header, then confirm the upload to
make the file visible. The URL only creates the object, never replaces one,
and refuses bodies over 500 MB. Asking again for an instrument path whose
upload was never confirmed returns a fresh URL for the same file, so a
failed PUT can be retried. Asking for an instrument path that holds an
API-uploaded file returns a URL for new contents, which replace the file's
contents on confirmation. A path the Sync app uploaded returns a 409. The
SDK's files.upload() runs all three steps; the
[Upload files](https://docs.labric.co/upload-files) guide shows them with
curl.

At least one of job_execution_id and instrument_id is required, except
in a job script, whose uploads default to the running job's execution.
Pass a job_execution_id for an artifact of a job execution, which also
records provenance linking the file to that execution, and pass an
instrument_id for data captured off-platform by an instrument the Sync app
cannot reach, which attaches the file to that instrument so instrument
triggers and parsers pick it up. Nothing can be uploaded under a parser
job's execution.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.files.create_upload_url(
    file_name="file_name",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_name:** `str` — The file name to record, e.g. results.csv.
    
</dd>
</dl>

<dl>
<dd>

**content_type:** `typing.Optional[str]` — MIME type of the file. Defaults to application/octet-stream, which is also substituted for types a browser could render as a page.
    
</dd>
</dl>

<dl>
<dd>

**job_execution_id:** `typing.Optional[str]` — The job execution producing the file, for a job artifact. A job script's upload defaults to the running job's execution.
    
</dd>
</dl>

<dl>
<dd>

**instrument_id:** `typing.Optional[str]` — The instrument that captured the file, for off-platform data.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/labric/files/client.py">confirm_upload</a>(...) -> FileUploadSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finish an upload after the PUT to its upload URL has succeeded.

Records the stored file's size and checksum, makes the file visible in
listings, and notifies triggers and parsers. Files over 500 MB and native
executables are discarded with a 400, as the one-request upload rejects
them. Confirming new contents for an API-uploaded file replaces its
contents and notifies triggers and parsers again, unless the contents are
unchanged. Rejected contents leave the file as it was. Confirming a file
that is already confirmed returns its record again without notifying anyone
twice. The [Upload files](https://docs.labric.co/upload-files) guide shows
the full sequence.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.files.confirm_upload(
    file_id="file_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/labric/files/client.py">get_content</a>(...) -> FileContentSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetch a source file's content for inspecting raw instrument output.

Returns a presigned download URL plus a best-effort UTF-8 text preview of
the first 64 KiB of the file, regardless of total size. Fetch the full bytes
via the URL when needed.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.files.get_content(
    file_id="file_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## agent
<details><summary><code>client.agent.<a href="src/labric/agent/client.py">run_stream</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run the Labric data-analysis agent and return its final answer
alongside the tool calls it made. With stream=true the response is
instead a stream of server-sent AgentRunEvent events, closing after a
terminal `result` event that carries the same summary, or an `error`
event if the run fails; prefer streaming for long analyses. Pass chat_id
to continue a saved conversation, or save=true to save the run as a new
chat visible in the web UI; if saving fails, the answer is still returned
but its chat_id is null. Tools that change data are available to the run
only when the API key holds the write scope.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.agent.run_stream(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**stream:** `typing.Literal` 
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**chat_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**save:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent.<a href="src/labric/agent/client.py">run</a>(...) -> AgentRunResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run the Labric data-analysis agent and return its final answer
alongside the tool calls it made. With stream=true the response is
instead a stream of server-sent AgentRunEvent events, closing after a
terminal `result` event that carries the same summary, or an `error`
event if the run fails; prefer streaming for long analyses. Pass chat_id
to continue a saved conversation, or save=true to save the run as a new
chat visible in the web UI; if saving fails, the answer is still returned
but its chat_id is null. Tools that change data are available to the run
only when the API key holds the write scope.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.agent.run_stream(
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**stream:** `typing.Literal` 
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**chat_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**save:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## jobs
<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">list</a>(...) -> typing.List[ToolsJobSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the organization's jobs, newest first.

Pass name to look up one job, since job names are unique within an
organization; the list is then empty or holds that job. Archived jobs
are left out unless archived is true.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**archived:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">create</a>(...) -> ToolsJobSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a job that runs a Python script on the platform.

The code becomes the job's script; declare its dependencies inline in a
PEP 723 `# /// script` block. The job then appears on the platform, where
it can be run and its executions reviewed. To change an existing job's
name, description, or code, use update_job instead.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.create(
    name="name",
    code="code",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — Name of the job. Unique within the organization.
    
</dd>
</dl>

<dl>
<dd>

**code:** `str` — Python source of the script the job runs. Declare dependencies inline in a PEP 723 `# /// script` block.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — What the job does, then the files or tables it reads and the tables or files it writes. One or two sentences.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — User-defined categories for grouping and filtering jobs. Stored in lowercase.
    
</dd>
</dl>

<dl>
<dd>

**category:** `typing.Optional[JobCategory]` — Whether the job's runs only read data (read_only) or also write it (write or parser). A parser job reads file data, structures it, and writes it to the Labric platform. It runs only on the platform. Its script reads its input files from disk, and its API key can call only the data write route. Its runs can write only parser tables, and no other caller can write those tables. A run keeps the category its job had when it started. The category cannot be changed while the job has pending or running runs.
    
</dd>
</dl>

<dl>
<dd>

**trigger_enabled:** `typing.Optional[bool]` — True runs the job automatically when its trigger fires.
    
</dd>
</dl>

<dl>
<dd>

**trigger_category:** `typing.Optional[JobTriggerCategory]` — What runs the job automatically: file_uploaded runs it on each uploaded file that matches the conditions; job_completed runs it on the output files of another job's executions; schedule configures a recurring cron schedule. Required when trigger_enabled is true.
    
</dd>
</dl>

<dl>
<dd>

**trigger_instrument_id:** `typing.Optional[str]` — Restricts a file_uploaded trigger to files from this instrument.
    
</dd>
</dl>

<dl>
<dd>

**trigger_conditions:** `typing.Optional[typing.Dict[str, typing.Any]]` — Filters on the triggering event. For file_uploaded, any of file_name_pattern, file_extensions (list of strings starting with '.'; files with no extension always pass), source_type, min_size_kb, and max_size_kb (both inclusive). file_name_pattern is a case-sensitive glob in which * matches any characters, including folder separators, ? matches one character, and '/' and '\' each match either separator. It must match the file's whole path or the part after any separator, so '*.csv' and 'run_*.csv' match files in any folder. For job_completed, source_job_ids (required list of job ids, with one item for a single job) and statuses (list drawn from completed and failed; defaults to completed). Each finished execution of a source job starts one run. source_job_id, a single job id, is deprecated but still accepted; use source_job_ids. For schedule, cron (required five-field expression: minute, hour, day of month, month, day of week) and timezone (required IANA timezone, e.g. America/Los_Angeles). Cron supports numbers, month and weekday names, *, ranges, lists, and steps.
    
</dd>
</dl>

<dl>
<dd>

**parameter_definitions:** `typing.Optional[typing.List[ParameterDefinitionSchema]]` — Inputs the script reads at run time. Each is rendered as a form control when the job is run on the platform. The script reads each one as a string from the environment variable __USER_INPUT_<parameter_name>. Write that name in full in the script so the job form can detect it. Creating or updating a job through the API does not add inputs from the code.
    
</dd>
</dl>

<dl>
<dd>

**network_access:** `typing.Optional[JobNetworkAccess]` — restricted lets the script reach the platform, the Python package index, and the allowed domains of the organization and the job. unrestricted lets it reach any host. An organization can forbid unrestricted jobs.
    
</dd>
</dl>

<dl>
<dd>

**network_allowed_domains:** `typing.Optional[typing.List[str]]` — Domains a restricted job reaches in addition to its organization's. Each is a hostname, such as api.example.com, which matches that host only, or *.example.com, which matches its subdomains. Domains apply to HTTP on port 80 and HTTPS on port 443. An organization can forbid per-job domains.
    
</dd>
</dl>

<dl>
<dd>

**sandbox_size:** `typing.Optional[JobSandboxSize]` — standard runs the script with 2 vCPUs and 2 GiB of memory. large runs it with 8 vCPUs and 8 GiB.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">get</a>(...) -> ToolsJobWithCodeSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get one job with the code of its current script.

Read the code before changing part of it with update_job, whose edits
must match the current script exactly.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.get(
    job_id="job_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">update</a>(...) -> ToolsJobSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Change a job's name, description, code, trigger, parameters, or
network access, or archive it.

Only the fields passed are changed. To change part of the script, pass
edits: exact replacements of text in the current script. Pass code only to
replace the whole script. New code is stored as a new version of the job's
script, so earlier executions keep the version they ran. The returned
script_version is the current version. To create a job, use create_job
instead.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.update(
    job_id="job_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — New name for the job.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — What the job does, then the files or tables it reads and the tables or files it writes. One or two sentences. Pass an empty string to clear it.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — New tags for the job, replacing its current tags. Pass an empty list to clear them.
    
</dd>
</dl>

<dl>
<dd>

**code:** `typing.Optional[str]` — Complete new Python source for the job's script, stored as a new script version. Declare dependencies inline in a PEP 723 `# /// script` block. For a change to part of the script, pass edits instead.
    
</dd>
</dl>

<dl>
<dd>

**edits:** `typing.Optional[typing.List[ScriptEditSchema]]` — Replacements applied in order to the job's current script, stored as a new script version. Each old_string is matched against the script as left by the edits before it. If any edit fails to match, no change is saved. Cannot be combined with code.
    
</dd>
</dl>

<dl>
<dd>

**archived:** `typing.Optional[bool]` — True archives the job, hiding it from the active job list; false restores it.
    
</dd>
</dl>

<dl>
<dd>

**trigger_enabled:** `typing.Optional[bool]` — True creates or replaces the job's trigger from the trigger fields; false removes it.
    
</dd>
</dl>

<dl>
<dd>

**trigger_category:** `typing.Optional[JobTriggerCategory]` — What runs the job automatically: file_uploaded runs it on each uploaded file that matches the conditions; job_completed runs it on the output files of another job's executions; schedule configures a recurring cron schedule. Required when trigger_enabled is true.
    
</dd>
</dl>

<dl>
<dd>

**trigger_instrument_id:** `typing.Optional[str]` — Restricts a file_uploaded trigger to files from this instrument.
    
</dd>
</dl>

<dl>
<dd>

**trigger_conditions:** `typing.Optional[typing.Dict[str, typing.Any]]` — Filters on the triggering event. For file_uploaded, any of file_name_pattern, file_extensions (list of strings starting with '.'; files with no extension always pass), source_type, min_size_kb, and max_size_kb (both inclusive). file_name_pattern is a case-sensitive glob in which * matches any characters, including folder separators, ? matches one character, and '/' and '\' each match either separator. It must match the file's whole path or the part after any separator, so '*.csv' and 'run_*.csv' match files in any folder. For job_completed, source_job_ids (required list of job ids, with one item for a single job) and statuses (list drawn from completed and failed; defaults to completed). Each finished execution of a source job starts one run. source_job_id, a single job id, is deprecated but still accepted; use source_job_ids. For schedule, cron (required five-field expression: minute, hour, day of month, month, day of week) and timezone (required IANA timezone, e.g. America/Los_Angeles). Cron supports numbers, month and weekday names, *, ranges, lists, and steps.
    
</dd>
</dl>

<dl>
<dd>

**parameter_definitions:** `typing.Optional[typing.List[ParameterDefinitionSchema]]` — Inputs the script reads at run time. Each is rendered as a form control when the job is run on the platform. The script reads each one as a string from the environment variable __USER_INPUT_<parameter_name>. Write that name in full in the script so the job form can detect it. Creating or updating a job through the API does not add inputs from the code.
    
</dd>
</dl>

<dl>
<dd>

**network_access:** `typing.Optional[JobNetworkAccess]` — restricted lets the script reach the platform, the Python package index, and the allowed domains of the organization and the job. unrestricted lets it reach any host. An organization can forbid unrestricted jobs.
    
</dd>
</dl>

<dl>
<dd>

**network_allowed_domains:** `typing.Optional[typing.List[str]]` — Domains a restricted job reaches in addition to its organization's. Each is a hostname, such as api.example.com, which matches that host only, or *.example.com, which matches its subdomains. Domains apply to HTTP on port 80 and HTTPS on port 443. An organization can forbid per-job domains. Replaces the job's current list. Pass an empty list to clear it.
    
</dd>
</dl>

<dl>
<dd>

**sandbox_size:** `typing.Optional[JobSandboxSize]` — standard runs the script with 2 vCPUs and 2 GiB of memory. large runs it with 8 vCPUs and 8 GiB.
    
</dd>
</dl>

<dl>
<dd>

**category:** `typing.Optional[ToolsUpdateJobSchemaCategory]` — Whether the job's runs only read data (read_only) or also write it (write or parser). A parser job reads file data, structures it, and writes it to the Labric platform. It runs only on the platform. Its script reads its input files from disk, and its API key can call only the data write route. Its runs can write only parser tables, and no other caller can write those tables. A run keeps the category its job had when it started. The category cannot be changed while the job has pending or running runs. Pass an empty string to clear it.
    
</dd>
</dl>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` — draft while the job is still being worked on; in_review once its author considers it ready for an admin to publish; published once it is ready for others to rely on. New jobs start as draft.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">run</a>(...) -> ToolsJobExecutionSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run a read-only job's script on the platform.

Only a job whose category is read_only can be run; any other job is
rejected with a 403. So is a job that triggers, directly or through
further jobs, a job whose category is not read_only.

Queues an execution and returns it immediately with status pending; a
worker then runs the script in a sandbox. Poll the execution with the get
tool until its status is final. Each call queues a new execution, so
retrying a request that may have succeeded runs the script again.

Pass file_ids to run the script on specific files, and parameters to set
the job's parameter_definitions.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric, RunJobSchema
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.run(
    job_id="job_id",
    request=RunJobSchema(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Optional[RunJobSchema]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">get_execution</a>(...) -> ToolsJobExecutionSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a job execution's status and, once it finishes, its error and logs.

Works for any execution: one queued by the run tool, opened by the start
tool, or started by a job's trigger.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.get_execution(
    execution_id="execution_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**execution_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">close</a>(...) -> OffPlatformJobExecutionSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Close a job execution as completed or failed.

Call this when an off-platform script finishes. Either status is final:
re-sending the same status is a no-op, and changing it is rejected. Only
executions opened by the start tool are accepted; the platform records
every other execution's status itself.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.close(
    execution_id="execution_id",
    status="completed",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**execution_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**status:** `UpdateJobExecutionStatusSchemaStatus` — How the execution ended. Either status is final: the execution cannot change status afterwards.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">start</a>(...) -> OffPlatformJobExecutionSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Open a job execution for a script running outside the platform.

Pass the returned job_execution_id to the write and upload-file tools so
everything one execution of the script produces is attributed to it and
can be inspected or reverted as a unit. Pass job_id to run under an
existing job, job_name to run under a job of that name (created if
missing), or neither to run under the default off-platform job.

The execution is marked running immediately. Close it as completed or
failed when the script finishes. Pass timeout_minutes to have the platform
fail it after that long if the script has not closed it, so a crashed
script does not leave it running forever.

A parser job runs only on the platform. Opening an execution under one
fails with 403.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric, StartJobExecutionSchema
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.start(
    request=StartJobExecutionSchema(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `typing.Optional[StartJobExecutionSchema]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/labric/jobs/client.py">revert</a>(...) -> RevertResultSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revert a job execution by deleting the rows it created.

Deletes the execution's created objects and their linked raw rows in one
transaction, for undoing a test write that failed validation. Updates and
deletes cannot be reversed and are reported as warnings in the result.
Returns 409 when another operation is writing to or reverting the
execution; retry shortly.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.jobs.revert(
    execution_id="execution_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**execution_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## visualizations
<details><summary><code>client.visualizations.<a href="src/labric/visualizations/client.py">list</a>(...) -> typing.List[VisualizationSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the organization's visualizations, filtered by publish status or
author if given.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.visualizations.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**exclude_publish_status:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**exclude_user:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.visualizations.<a href="src/labric/visualizations/client.py">create</a>(...) -> VisualizationSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a visualization. Rejects a specification that fails to build a
chart from the data. If a visualization draws the same chart from the same
data, returns it instead, regardless of name and labels.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.visualizations.create(
    name="name",
    specification={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateVisualizationSchema` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.visualizations.<a href="src/labric/visualizations/client.py">get</a>(...) -> VisualizationSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the visualization with its specification and dataset.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.visualizations.get(
    visualization_id="visualization_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**visualization_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.visualizations.<a href="src/labric/visualizations/client.py">delete</a>(...) -> ModelDeletedSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a visualization together with the dashboard items that show it.
The response lists the deleted dashboard items as affected objects.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.visualizations.delete(
    visualization_id="visualization_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**visualization_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.visualizations.<a href="src/labric/visualizations/client.py">update</a>(...) -> VisualizationSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes a visualization's name, description, publish status, dataset,
or specification. Only the fields passed are changed. Requires edit
access to the visualization.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.visualizations.update(
    visualization_id="visualization_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**visualization_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — New name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — New description, or null to clear it.
    
</dd>
</dl>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` — New publish status. Authors may submit their own drafts for review. Any other change requires an organization admin.
    
</dd>
</dl>

<dl>
<dd>

**dataset_id:** `typing.Optional[str]` — ID of the dataset the visualization plots.
    
</dd>
</dl>

<dl>
<dd>

**specification:** `typing.Optional[typing.Dict[str, typing.Any]]` — New chart specification. It replaces the saved one whole.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## datasets
<details><summary><code>client.datasets.<a href="src/labric/datasets/client.py">list</a>(...) -> typing.List[DatasetSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the organization's datasets, filtered by publish status or author
if given.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.datasets.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**exclude_publish_status:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**exclude_user:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="src/labric/datasets/client.py">create</a>(...) -> DatasetSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a dataset. Rejects a query that fails to run against the
organization's data. If a dataset with the same name, query, and default
parameters exists, returns it instead.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.datasets.create(
    name="name",
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — Name, unique among the organization's datasets.
    
</dd>
</dl>

<dl>
<dd>

**query:** `str` — SQL query: a single read-only SELECT statement. Reference parameters as :name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Description shown with the dataset.
    
</dd>
</dl>

<dl>
<dd>

**default_parameters:** `typing.Optional[typing.Dict[str, typing.Any]]` — Default values for the query's parameters, keyed by name. Give one for every parameter the query uses.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="src/labric/datasets/client.py">get</a>(...) -> DatasetSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the dataset with its query and default parameters.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.datasets.get(
    dataset_id="dataset_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataset_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="src/labric/datasets/client.py">delete</a>(...) -> ModelDeletedSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a dataset together with the visualizations built on it and the
dashboard items that show them. The response lists the deleted
visualizations as affected objects. Fails with 409 while an ML model
version trained on the dataset exists.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.datasets.delete(
    dataset_id="dataset_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataset_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="src/labric/datasets/client.py">update</a>(...) -> DatasetSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes a dataset's name, description, publish status, query, or
default parameters. Only the fields passed are changed. Requires edit
access to the dataset. Visualizations built on the dataset plot the new
query the next time they load.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.datasets.update(
    dataset_id="dataset_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataset_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — New name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — New description, or null to clear it.
    
</dd>
</dl>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` — New publish status. Authors may submit their own drafts for review. Any other change requires an organization admin.
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` — New SQL query: a single read-only SELECT statement. Reference parameters as :name.
    
</dd>
</dl>

<dl>
<dd>

**default_parameters:** `typing.Optional[typing.Dict[str, typing.Any]]` — Default values for the query's parameters, keyed by name. They replace the saved defaults whole.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## tools
<details><summary><code>client.tools.<a href="src/labric/tools/client.py">write</a>(...) -> typing.List[typing.Dict[str, typing.Any]]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Write records to a table.

Deprecated: use write_data (client.data.write), which writes several
tables and raw series in one transaction.

Inserts or updates records in the specified target table. Supports batch
inserts, upserts with match columns, default value functions (DATETIME_NOW,
UUID4), and optional dry-run validation. A job execution is created
automatically if one is not provided.

Core tables are writable only if they appear in the write allowlist. Tables
that describe the organization itself, such as organizationmember, are
read-only and can only be reached through the read tool. Files are written
through the /v1/files routes, which also create images. Parser tables are
not writable on this route. A parser job's run cannot use this route and
must use write_data. A write under a parser job's execution, or one that
would create an execution of a parser job, fails with 403. job_name is
ignored when job_execution_id is given.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.tools.write(
    target_name="target_name",
    target_type="table",
    data=[
        {
            "key": "value"
        }
    ],
    mode="mode",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**target_name:** `str` — The name of the table to write to.
    
</dd>
</dl>

<dl>
<dd>

**target_type:** `LabricWriteSchemaTargetType` — The type of target. Currently 'table' or 'core-table'. Only some core tables are writable. Tables describing the organization, such as organizationmember, are read-only.
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.List[typing.Dict[str, typing.Any]]` — List of record dicts to write. Leading and trailing whitespace is automatically removed from strings before they are stored or matched. JSON object keys are kept as given.
    
</dd>
</dl>

<dl>
<dd>

**mode:** `str` — Write mode (e.g. 'create', 'create-or-update').
    
</dd>
</dl>

<dl>
<dd>

**batch_insert_ok:** `typing.Optional[bool]` — If True, allow batch insert of multiple records.
    
</dd>
</dl>

<dl>
<dd>

**params_to_match_for_update:** `typing.Optional[typing.List[str]]` — Column names to match on when updating existing records.
    
</dd>
</dl>

<dl>
<dd>

**on_match:** `typing.Optional[LabricWriteSchemaOnMatch]` — How a matched record takes the provided columns in create-or-update mode. 'fill_missing' only sets columns that are currently null. 'overwrite' replaces them, and a provided null clears the column. Columns absent from the record and default functions never overwrite an existing value.
    
</dd>
</dl>

<dl>
<dd>

**defaults:** `typing.Optional[typing.Dict[str, typing.Optional[str]]]` — Map of field names to default function names (e.g. 'DATETIME_NOW', 'UUID4').
    
</dd>
</dl>

<dl>
<dd>

**job_execution_id:** `typing.Optional[str]` — Existing job execution ID to associate with this write. If omitted, a new one is created.
    
</dd>
</dl>

<dl>
<dd>

**job_name:** `typing.Optional[str]` — Name for the auto-created job. Defaults to 'Off-Platform Manual Job'.
    
</dd>
</dl>

<dl>
<dd>

**collect_output:** `typing.Optional[bool]` — If True, return the written records in the response.
    
</dd>
</dl>

<dl>
<dd>

**dry_run:** `typing.Optional[bool]` — If True, resolve references, check table and column validity, and return the execution plan without committing changes.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tools.<a href="src/labric/tools/client.py">read</a>(...) -> typing.List[typing.Dict[str, typing.Any]]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Read records from a table.

Deprecated: use execute_sql (client.data.query) to read rows. To
point a write at an existing row, use a lookup such as {"name": "S-001"}
in write_data instead of reading the row's id first.

Returns records from the specified table matching the given filters.
Use 'single' mode to retrieve exactly one record, or 'multiple' mode
to retrieve all matching records.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.tools.read(
    target_name="target_name",
    target_type="table",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**target_name:** `str` — The name of the table to read from.
    
</dd>
</dl>

<dl>
<dd>

**target_type:** `LabricReadSchemaTargetType` — The type of target. Either 'table' or 'core-table'.
    
</dd>
</dl>

<dl>
<dd>

**filters:** `typing.Optional[typing.Dict[str, typing.Any]]` — Key-value filters to apply to the query. Omit to match all records. A key may follow a foreign key onto another readable table, as in instrument_type__name; tables the read tool does not return are not traversable.
    
</dd>
</dl>

<dl>
<dd>

**mode:** `typing.Optional[LabricReadSchemaMode]` — 'single' returns exactly one record and throws an error if more than one matching record exists, 'multiple' returns all matches.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## images
<details><summary><code>client.images.<a href="src/labric/images/client.py">list_similar</a>(...) -> SimilarImageMatchesSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the organization's images that look most like an image, most
similar first.

Each result has a similarity from -1 to 1, where higher means more alike.
Pass min_similarity to leave out weaker matches. Similarity values can
change when the platform updates how it compares images, so use them to
rank results and not as stored thresholds.

The file must be a processed image that has been analyzed for similarity.

Each result also has a signed thumbnail_url. Signed URLs expire, so download
thumbnails soon after listing them. Returns 409 when the image has not been
analyzed for similarity.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.images.list_similar(
    file_id="file_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**min_similarity:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/labric/images/client.py">view</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Look at an uploaded image file so you can describe, compare, or answer
questions about its content. Only works on image files the platform has
finished processing, which list_files reports with an
image_processing_status of completed. Select the user's Frame N with
frame_index=N-1. The default index 0 selects Frame 1.

With no region it shows the whole image, downscaled to fit. To zoom in,
pass a region in the original image's pixel coordinates: x and y are its
top-left corner, and width and height default to the rest of the image.
Smaller regions are shown at higher resolution, up to the original pixels.

Returns the view as a webp, which the X-Image-View response header
describes.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.images.view(
    file_id="file_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**x:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**y:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**width:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**height:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**frame_index:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/labric/images/client.py">list_annotations</a>(...) -> typing.List[AnnotationSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the masks saved on an image, oldest first.

Each annotation has a label, an is_human_vetted flag, and a signed mask_url
for the binary mask PNG. Signed URLs expire, so download masks soon after
listing them. Results include unvetted masks from automated saves. Only
human-vetted masks feed training. The file must be a processed image.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.images.list_annotations(
    file_id="file_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**frame_index:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/labric/images/client.py">annotate</a>(...) -> typing.List[AnnotationSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Save masks on an image as annotations, one per entry.

Each entry is a binary mask PNG (white-on-transparent, base64-encoded)
for a label; labels are created on first use. Saving is additive, so
a label can accumulate several masks on the same image. The annotations
a segmentation model returns from predict can be passed straight through;
each names the file it was predicted for, and one for a different file
rejects the request. Leave is_human_vetted false for automated saves:
the mask editor flags unvetted masks for review, and only vetted masks
feed training. The file must be a processed image. All-or-nothing: one
bad entry rejects the whole request.

Masks saved with a job_execution_id are deleted when that execution is
reverted. In a job script, saves default to the running job's execution.
No masks can be saved under a parser job's execution.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric, SaveAnnotationSchema
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.images.annotate(
    file_id="file_id",
    annotations=[
        SaveAnnotationSchema(
            mask="mask",
            label="label",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**annotations:** `typing.List[SaveAnnotationSchema]` 
    
</dd>
</dl>

<dl>
<dd>

**job_execution_id:** `typing.Optional[str]` — The job execution producing the masks, so reverting it deletes them. A job script's saves default to the running job's execution.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/labric/images/client.py">view_annotation</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Look at one saved annotation to judge whether its mask is right.

Returns a webp of a square of the image around the annotation, with the
mask's painted area tinted orange. Pass show_mask=false to get the same
square without the tint, which shows the pixels the mask covers. A small
annotation is enlarged to 256 pixels across. The X-Image-View response
header describes the view, and its summary says when the annotation is too
long to fit in the square. Get annotation ids from get_image_annotations.
Returns 400 for an annotation that cannot be shown, such as one whose mask
is empty.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.images.view_annotation(
    file_id="file_id",
    annotation_id="annotation_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**annotation_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**show_mask:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## data
<details><summary><code>client.data.<a href="src/labric/data/client.py">write</a>(...) -> WriteDataResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Insert, upsert, update, or delete rows across tables, and write raw
series, in a single transaction.

Table writes target the organization's tables from get_schema or core
tables such as experiment, operation, and carrier. They are applied in
request order, so one request can create a sample and then the
measurements that reference it: label a row with "_ref": "s1" and point at
it with "@s1" from a foreign key column of any later row. A foreign key may
also be a lookup object such as {"name": "S-001"} that matches exactly one
row that existed before the request. Primary keys are generated when
omitted where the table allows it, and are always returned in input
order.

The operationsubject and entityderivation core tables link rows of other
tables. Their object_id, parent_id, and child_id columns name a row of the
table given beside them, by id or by an "@s1" reference to an earlier row.
These tables take only insert and delete. An insert that repeats a stored
link returns the stored row. An operation subject with a role fills in the
role of a stored subject of the same entity that has none.

A series holds the points of one parent row in a raw table as one list per
column. Writing a series replaces the parent's existing series in that
table, so repeating a write is safe. The server fills in the primary key,
the parent foreign key, and an integer order column.

Only a parser job's run on the platform can write a parser table. The run
can write only parser tables, and only under its own execution. Its API key
can call no other route. No other caller can write under a parser job's
execution or create one by writing. A run keeps the category its job had
when it started. A request that breaks one of these rules fails with 403
and writes nothing. A row inserted into a non-raw parser table stores the
set of files its run reads in its file_set_id column. Updates leave the
column unchanged. Writes that set it manually fail.

Every row, series, and lookup is checked before anything is written, and
all of those problems are reported together in errors. Each has a path
naming its place in the request, such as tables[1].rows[0].sample. Keys
for upsert, update, and delete are matched, and linked rows are checked,
as each table write is applied. Any failure rolls back the whole request.
The write is recorded under the given job execution, the running job's
execution when called from a job script, or a new one. job_name applies
only to a new one. Reverting that execution deletes the rows it created
along with their series. Updates, deletes, and series written to existing
parents are not undone.

The request body must be under 4.5 MB, which the row and series value
limits keep most requests within.

A write that waits too long on rows other writes are changing fails with
429 and changes nothing. Retry it after the Retry-After header's delay.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.data.write()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tables:** `typing.Optional[typing.List[TableWrite]]` — Table writes, applied in order. A row may reference only rows that appear before it. At most 10,000 rows across all table writes.
    
</dd>
</dl>

<dl>
<dd>

**series:** `typing.Optional[typing.List[SeriesWrite]]` — Raw series, applied after the table writes. Writing a series replaces any series the parent already has in that table. At most 250,000 values across all columns of all series.
    
</dd>
</dl>

<dl>
<dd>

**job_execution_id:** `typing.Optional[str]` — Job execution to record this write under. When omitted, a job script's write uses the running job's execution. Other writes get a new execution, returned so the write can be reverted as a unit.
    
</dd>
</dl>

<dl>
<dd>

**job_name:** `typing.Optional[str]` — Name of the job an auto-created execution belongs to. Defaults to 'Off-Platform Manual Job'.
    
</dd>
</dl>

<dl>
<dd>

**dry_run:** `typing.Optional[bool]` — Run every validation and constraint check, then roll back instead of committing.
    
</dd>
</dl>

<dl>
<dd>

**return_rows:** `typing.Optional[bool]` — Include the written rows of each table write in its result.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.data.<a href="src/labric/data/client.py">query</a>(...) -> CappedQueryResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Execute a read-only SQL query.

Runs the query as PostgreSQL against the organization's read replica, so
it cannot mutate data. Only SELECT statements are accepted. Supports positional
parameters: write %s placeholders in the query and pass the values in
order in the params list. Named :param placeholders belong to saved
dataset queries and are not accepted here. Use the schema tool to discover tables
first, and reference each column by its sql_column_name — foreign keys
carry an _id suffix in SQL (e.g. a 'sample' reference is the 'sample_id'
column).

A query is cancelled after 90 seconds.
At most 10,000 rows are returned, and truncated is true when the
query produced more. Aggregate, filter, or page with LIMIT and OFFSET to keep
a result within that.

The replica can lag behind recent writes. A job run started by another job's
completion sees everything that job wrote, and every other write committed
before it completed, except in a table the replica is still copying for the
first time. If the replica has not caught up in time, that run's query gets a
503 with a Retry-After header.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.data.query(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**params:** `typing.Optional[typing.List[typing.Any]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.data.<a href="src/labric/data/client.py">get_schema</a>(...) -> typing.List[QueryableTableSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Describe the organization's data schema.

Returns the tables SQL queries can target, each with its semantic category
(e.g. raw vs. curated), description, declared indexes, and column definitions
with types, nullability, uniqueness, and foreign-key targets. Each column
carries two names: 'name' is what the read and write tools accept, and
'sql_column_name' is the physical column for SQL queries (a column holding
another row's key carries an _id suffix).
The org's own tables are followed by the platform tables (core_experiment,
core_instrument, and similar) that SQL queries can join against, ending with
core_user, which holds the org's members; those have no id or semantic
category. Use it to write queries and to plan which tables a job populates
and how rows link.

The full schema is large. Call list_tables first, then pass tables to
describe only the tables a task needs.

Fields that are null and flags that are false are omitted.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.data.get_schema()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tables:** `typing.Optional[typing.List[str]]` — Names of the tables to describe, as list_tables returns them. Omit to describe every table.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.data.<a href="src/labric/data/client.py">list_tables</a>() -> typing.List[TableSummarySchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the tables SQL queries can target, without their columns.

Returns each table's name, semantic category, description, column count,
and the tables its foreign keys reference: the org's own tables first, then
the platform tables (core_experiment, core_instrument, and similar), whose
descriptions are cut to one line. Call this first to find the tables a task needs and how they join, then pass
their names to get_schema for the columns.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.data.list_tables()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## dashboards
<details><summary><code>client.dashboards.<a href="src/labric/dashboards/client.py">list</a>(...) -> typing.List[DashboardSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the organization's dashboards, filtered by publish status or
author if given. Items are omitted. Get a dashboard to see its items.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.dashboards.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**exclude_publish_status:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**exclude_user:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dashboards.<a href="src/labric/dashboards/client.py">create</a>(...) -> DashboardSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a dashboard and any new visualizations among its items in one
transaction. New visualizations are validated as in Create a visualization.
If a dashboard with the same items exists, returns it instead, regardless
of name and layout.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment
from labric.dashboards import CreateDashboardSchemaItemsItem_Text

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.dashboards.create(
    name="name",
    items=[
        CreateDashboardSchemaItemsItem_Text(
            text="text",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — Name, unique among the organization's dashboards.
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[CreateDashboardSchemaItemsItem]` — Items, in layout order.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Summary shown under the dashboard's name.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dashboards.<a href="src/labric/dashboards/client.py">get</a>(...) -> DashboardSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the dashboard with its items.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.dashboards.get(
    dashboard_id="dashboard_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dashboard_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dashboards.<a href="src/labric/dashboards/client.py">delete</a>(...) -> ModelDeletedSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a dashboard together with its items. The response lists the
deleted items as affected objects.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.dashboards.delete(
    dashboard_id="dashboard_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dashboard_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dashboards.<a href="src/labric/dashboards/client.py">update</a>(...) -> DashboardSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes a dashboard's name, description, or publish status. Only the
fields passed are changed. Requires edit access to the dashboard.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.dashboards.update(
    dashboard_id="dashboard_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dashboard_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — New name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — New description, or null to clear it.
    
</dd>
</dl>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` — New publish status. Authors may submit their own drafts for review. Any other change requires an organization admin.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## notifications
<details><summary><code>client.notifications.<a href="src/labric/notifications/client.py">send</a>(...) -> SentNotificationSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a message to your own inbox, and to your email if you have enabled
email for the Message category in your notification preferences. Sends are
capped per hour and per organization per day; a 429 response carries a
Retry-After header. Messages sent with an API key are attributed to it, so
the recipient can tell where they came from.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.notifications.send(
    title="title",
    dedupe_key="dedupe_key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**title:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**dedupe_key:** `str` — Idempotency key; a repeat send with the same key is dropped
    
</dd>
</dl>

<dl>
<dd>

**body:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**action_url:** `typing.Optional[str]` — Platform path the notification opens, such as /jobs/<id>
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.Optional[typing.Dict[str, typing.Any]]` — Structured context stored with the notification. The keys sender and api_key_id are reserved for sender attribution.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## organization
<details><summary><code>client.organization.<a href="src/labric/organization/client.py">get</a>() -> ExternalOrganizationSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the organization the caller's credential is scoped to.

Every other call reads and writes this organization's data. Call this to
confirm the organization before acting on a request that names one.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.organization.get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## models
<details><summary><code>client.models.<a href="src/labric/models/client.py">predict</a>(...) -> PredictResponseSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run predictions with a trained ML model.

Identify the model by ml_model_id, or by ml_model_name (the name of a
non-archived model). Each row in data maps the model's feature columns to
values; list_ml_models shows the columns each model expects. Returns one
prediction per input row, plus per-class probabilities for classifiers.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.models.predict(
    data=[
        {
            "key": "value"
        }
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**data:** `typing.List[typing.Dict[str, typing.Any]]` 
    
</dd>
</dl>

<dl>
<dd>

**pixel_threshold:** `typing.Optional[float]` — Segmentation models only. A pixel belongs to a predicted region when the model's probability for it exceeds this. Lower values find fainter regions and grow existing ones. Higher values keep only confident pixels. Probabilities are uncalibrated, so useful values depend on the model.
    
</dd>
</dl>

<dl>
<dd>

**min_region_pixels:** `typing.Optional[int]` — Segmentation models only. Drops predicted regions with fewer pixels than this. Pixels are counted on the hole-filled mask at the model's inference resolution.
    
</dd>
</dl>

<dl>
<dd>

**max_hole_pixels:** `typing.Optional[int]` — Segmentation models only. Fills enclosed holes of up to this many pixels in each predicted mask before it is split into regions. Null fills every hole. 0 keeps all holes, so ring-shaped predictions stay rings.
    
</dd>
</dl>

<dl>
<dd>

**min_confidence:** `typing.Optional[float]` — Segmentation models only. Drops predicted regions whose confidence, the mean probability of their pixels, is below this.
    
</dd>
</dl>

<dl>
<dd>

**ml_model_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**ml_model_name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="src/labric/models/client.py">get</a>(...) -> ToolsMlModelDetailWithLogSummarySchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get one ML model's training status and results.

Once the newest version's training job ends, training_log_summary describes
the run: how the job exited, how long each phase took, dataset facts such as
the size of the holdout split, the final exception, and the most frequent
warnings. Read the job's output with get_ml_model_training_log.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.models.get(
    ml_model_id="ml_model_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ml_model_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="src/labric/models/client.py">delete</a>(...) -> ModelDeletedSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a model and all its versions.

Pending or running training is cancelled first, which stops its cloud training
jobs. The response lists the deleted versions in affected_objects.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.models.delete(
    ml_model_id="ml_model_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ml_model_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="src/labric/models/client.py">get_training_log</a>(...) -> TrainingLogSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Read the output of an ML model's training job, oldest line first.

Reads the newest version unless version_number names another. Returns the
last tail lines that match streams and search, with the version's status and
training_log_summary, which is null until the job ends. To find problems in a
long log, filter to the warning and error streams or search for a term
first. A running job uploads its output about every 30 seconds. The log keeps
the job's last 5,000 lines. It is empty before the job starts, and for
versions trained before training logs were saved.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.models.get_training_log(
    ml_model_id="ml_model_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ml_model_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**version_number:** `typing.Optional[int]` — The version to read. Defaults to the newest version.
    
</dd>
</dl>

<dl>
<dd>

**tail:** `typing.Optional[int]` — How many of the last matching lines to return.
    
</dd>
</dl>

<dl>
<dd>

**streams:** `typing.Optional[typing.Union[GetTrainingLogModelsRequestStreamsItem, typing.Sequence[GetTrainingLogModelsRequestStreamsItem]]]` — Keep only lines from these streams, e.g. warning and error.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Keep only lines that contain this text, ignoring case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="src/labric/models/client.py">list</a>() -> typing.List[ToolsMlModelDetailSchema]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the organization's ML models, newest first.

Returns every non-archived model with its task type, target and feature
columns, training status, and evaluation metrics. The status describes the
newest version. A model serves predictions only while currently_active is
true; a retrain stops it serving until the new version is ready.

Requires an API key with the `read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.models.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="src/labric/models/client.py">train</a>(...) -> ToolsMlModelDetailSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Train a new ML model on a dataset, or retrain an existing one.

To train a new model, pass name and omit ml_model_id. To retrain, pass
ml_model_id and omit name; the model keeps its name and gains a new
version. For dataset training, pass dataset_id and target_column. Every
named column must exist in the dataset. Training runs in the background;
check its progress with get_ml_model.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.models.train(
    target_column="target_column",
    dataset_id="dataset_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**target_column:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**dataset_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**task_type:** `typing.Optional[MlModelTaskType]` 
    
</dd>
</dl>

<dl>
<dd>

**quality_preset:** `typing.Optional[QualityPreset]` 
    
</dd>
</dl>

<dl>
<dd>

**feature_columns:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**image_columns:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**problem_type:** `typing.Optional[MlProblemType]` 
    
</dd>
</dl>

<dl>
<dd>

**ml_model_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="src/labric/models/client.py">cancel_training</a>(...) -> ToolsMlModelDetailSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel the model's in-flight training runs.

Overlapping retrains can leave several versions pending or training at
once, so the cancel is model-wide: every in-flight version is marked
'cancelled' and its cloud training jobs are stopped. Fails when no
training is pending or running.

Requires an API key with the `write` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from labric import Labric
from labric.environment import LabricEnvironment

client = Labric(
    api_key="<token>",
    environment=LabricEnvironment.DEFAULT,
)

client.models.cancel_training(
    ml_model_id="ml_model_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ml_model_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

