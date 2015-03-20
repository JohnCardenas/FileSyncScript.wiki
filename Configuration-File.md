A configuration file is necessary to run both the FileSync.ps1 and the SyncLogReporting.ps1 script. The configuration file is XML-based and may be located on an network share and passed to a script via UNC path.

There is no XSD schema file yet, but this will follow in a future release. An example configuration file follows.

    <?xml version="1.0" encoding="iso-8859-1"?>
    <syncConfig
        syncBatchName="TPS Reports"
        retries="10"
        retryWaitTime="30"
        localLogFolder="C:\TPSReports\SyncLog"
        remoteLogFolder="\\fileshare\TPSReportSync\Logs"
        computerOU="OU=Laptops,OU=Computers,OU=HQ,DC=domain,DC=local"
        reportEmailServer="smtp.domain.local"
        reportEmailFrom="TPSSyncReport@domain.local"
        reportEmailTo="ReportRecipient@domain.local"
        reportEmailSubject="TPS Reports Sync Status"
    >
        <fileSync
            jobName="CategoryA"
            displayName="TPS Category A"
            remoteRoot="\\domain.local\TPS\Category A"
            localRoot="C:\TPSReports\Category A"
            includeEmptyFolders="false"
        >
            <exclude>new</exclude>
            <exclude>reviewing</exclude>
        </fileSync>
        <fileSync
            jobName="CategoryB"
            displayName="TPS Category B"
            remoteRoot="\\domain.local\TPS\Category B"
            localRoot="C:\TPSReports\Category B"
            includeEmptyFolders="false"
        />
        <fileSync
            jobName="LegalHold"
            displayName="TPS Legal Holds"
            remoteRoot="\\domain.local\TPS\Legal Holds"
            localRoot="C:\TPSReports\Legal Holds"
        />
    </syncConfig>

### Elements

* **&lt;syncConfig&gt;**
    * Contains one or more **&lt;fileSync&gt;** elements.
    * Attributes:
        * _syncBatchName_ - Name of this sync batch; used for displaying to users and in reporting
        * _retries_ - Number of times robocopy should try to copy a file if it encounters an error
        * _retryWaitTime_ - Number of seconds to wait between retries
        * _localLogFolder_ - Where FileSync.ps1 should save local sync logs from robocopy; recommended to be a subfolder under your _localRoot_ in **&lt;fileSync&gt;** definitions
        * _remoteLogFolder_ - Where FileSync.ps1 should save summary logs for use by the SyncLogReporting.ps1 reporting script
        * _computerOU_ - Used by SyncLogReporting.ps1 to fetch a list of computers that should be running the sync script
        * _reportEmailServer_ - SMTP server SyncLogReporting.ps1 should use to send e-mail from
        * _reportEmailFrom_ - E-mail address that SyncLogReporting.ps1 should use to originate e-mails
        * _reportEmailTo_ - E-mail address that should receive sync log reports; used by SyncLogReporting.ps1
        * _reportEmailSubject_ - E-mail subject for report e-mails; used by SyncLogReporting.ps1
* **&lt;fileSync&gt;**
    * Job definitions for a batch. Can contain **&lt;exclude&gt;** elements for excluding certain files or folders from robocopy
    * Attributes:
        * _jobName_ - Identifier for a given job; should not have any spaces
        * _displayName_ - Name of this job shown to end users and in reports
        * _remoteRoot_ - UNC path to synchronize files from
        * _localRoot_ - Local path to synchronize files to
        * _includeEmptyFolders_ (optional; default true) - If set to false, robocopy will exclude empty folders from the sync job