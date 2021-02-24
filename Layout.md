# What

A simple container to manage pytorch-based document label-making supporting single or multiple tags, based on the model.

# Parts

1. Fargate instances ?? (ML training runs long, processing might run long)
2. S3 bucket
3. SQS queue to let people know we're done ????

# Jobs and job classes

Job classes are separate trained models, ie. `commons_resources_spam` or `commons_resources_autotags`. Whether a job class supports single or multiple labeling is decided by a `S` prefix for single label per document or `M` for multiple labels per document. This prefix precedes the job class name immediately, ie. `Scommons_resources_spam` means it can have only one label per document.

Jobs are separate jobs that either train the job class or analyse documents in it. They can be anything as long as they are unique. A simple `YYYYmmDDHHmmSS` format or a Unix epochal timestamp is adequate.

# Filenames

The base part is always made up of `<Type><jobclass>-<jobid>`, like `Scommons_resources_spam-20210224225803`.

## Input filename extensions

- `.train.csv`: this signals a training file, ie when we launch and see one like this, we know we will need to create or update the model associated with this jobclass.
- `.classify.csv`: this signals a processing job, where each row is a document to be processed.
- `.classify.txt`: a simpler way to define a processing job, one-document-per-line as well.
- `.run`: a flag file that shows this particular job is being or has been processed. Any job that has this "runfile" is not considered eligible to processing.

## Output filename extensions

- `.trained.json`: results of a training job
- `.classified.json`: these are the results of a classification job.
- `.done`: only jobs that have `.done` file flag present can be considered complete and their results processable.
- `.log`: the log file for the job, hopefully containing both the debug, info and error level log items.

# Formats

## Input

Input files are UTF8-encoded, comma-separated, double-quote enclosed CSV files, or plain text files, where one row equals one document.

Training files have the structure:
- for single classification, `"<LABEL>","<DOCUMENT-ID>","<document-contents>"<newline>`,
- for multiple classification, `"<LABEL1>|<LABEL2>[|...]","<DOCUMENT-ID>","<document-contents>"<newline>`,
- if there are only two rows, and if `<document-contents>` begins with `!ID:<alnum-id>!<space>`, then the `<DOCUMENT-ID>` becomes `<alnum-id>` and the `<document-contents>` should exclude this ID prefix.

Processing files have the structure:
- either a CSV with `"<DOCUMENT-ID>","<document-contents>"<newline>` lines,
- or a CSV with `!ID:<DOCUMENT-ID>! <document-contents><newline>` lines,
- or a TXT with `!ID:<DOCUMENT-ID>! <document-contents><newline>` lines,
- where each line is considered a separate document.

## Output

Output files are UTF8-encoded JSON lines files.

Classification job output files have the following structure: `{"docId":"<id>","dominant":"<label-with-highest-score>","labels":[{"name":"<label>","score":<score>}[,...]]}`. `<score>` is a float between 0 and 1.

Training job output files have whatever structure pytorch spews.

Log files are supposed to be plain text, standard syslog format.

## Model files

Model files hold the current state of the ML-trained models. ?? EXTENSION? They are only written when a training job runs. They have the format `<Type><jobclass>.json`. ?? MULTI-FILE?

## Flag files

Flag files are empty files.

# S3 bucket structure

- `/input/` dir is reserved for input and `.run` files.
- `/output/` dir is reserved for output JSON and `.done`, `.log` files.
- `/model/` dir is where models are stored.

We don't care about anything else.

# Workflow

1. When the Fargate instance boots up, it checks the input dir in the S3 bucket, and checks for any files that does not have a `.run` counterpart. It picks the first training job, if it doesn't find one, then it picks the first processing job. If there is nothing to do, it quits.

2. It launches either the (re)training mode or the processing mode. For retraining, the current model must be loaded. If it's a processing job, but there is no pretrained model with that jobclass name, we should quit, writing a `.done` file in the output dir, but no result file, and an error message in the `.log` file.

3. All output from the processing must be captured and flushed out to the `.log` file.

4. If it was a training job, then the (re)trained model must be flushed out the corresponding location on S3, and the results of the training should be written in the output dir and the `.done` file as well.

5. If it was a processing job, then the result JSON lines file must be written to the output dir, along with the `.done` file.

6. Write `.log` file as well.

7. SQS notification???!?

8. WIN

9. Shutdown
