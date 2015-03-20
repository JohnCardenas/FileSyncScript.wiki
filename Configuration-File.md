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