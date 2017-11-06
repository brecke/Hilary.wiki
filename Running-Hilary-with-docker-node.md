```
/**
 * Uncomment below for non-docker node
 */
const LOCALHOST = 'localhost';
config.ui.path = './3akai-ux';
config.cassandra.hosts = ['oae-cassandra'];
config.cassandra.timeout = 24000;
config.redis.host = 'oae-redis';
// config.servers.serverInternalAddress = '0.0.0.0'; // null otherwise
// tmpDir = '/Users/miguel/Work/Hilary/tmp'; // change to your own Hilary temp path
config.search.hosts = [
    {
        'host': 'oae-elasticsearch',
        'port': 9200
    }
];
config.mq.connection.host = 'oae-rabbitmq';
config.previews.enabled = true;
// config.previews.office.binary = '/Applications/LibreOffice.app/Contents/MacOS/soffice'; // change to your own path
// config.previews.pdf2htmlEX.binary = '/usr/local/bin/pdf2htmlEX'; // change to your own path
// config.previews.pdftotext.binary = '/usr/local/bin/pdftotext'; // change to your own path
config.email.transport = 'sendmail';
config.etherpad.hosts = [
    {
        'host': 'oae-etherpad',
        'port': 9001
    }
];
```