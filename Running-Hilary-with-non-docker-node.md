Add the following at the end of `config.js` (valid for mac osx):

```
/**
 * Uncomment below for non-docker node
 */
const LOCALHOST = 'localhost';
config.ui.path = './3akai-ux';
config.cassandra.hosts = [LOCALHOST];
config.redis.host = LOCALHOST;
config.servers.serverInternalAddress = '0.0.0.0';
tmpDir = '/Users/miguel/Work/Hilary/tmp'; // change to your own Hilary temp path
config.search.hosts = [
    {
        'host': LOCALHOST,
        'port': 9200
    }
];
config.mq.connection.host = LOCALHOST;
config.previews.enabled = true;
config.previews.office.binary = '/Applications/LibreOffice.app/Contents/MacOS/soffice'; // change to your own path
config.previews.pdf2htmlEX.binary = '/usr/local/bin/pdf2htmlEX'; // change to your own path
config.previews.pdftotext.binary = '/usr/local/bin/pdftotext'; // change to your own path
config.email.transport = 'sendmail';
config.etherpad.hosts = [
    {
        'host': LOCALHOST,
        'port': 9001
    }
];
```