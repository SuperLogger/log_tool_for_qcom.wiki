# Precondition
You must have a basic knowledge of python.

# Custom Introduction
You can customize your own log analysis content through the file `extern.py`.
```
# -----------------------------------------------------------------------------
# extern.py
#
# Copyright (c) 2022, ***Please complete your copyright*** , All Rights Reserved.
# -----------------------------------------------------------------------------
# -- coding:utf-8 --

import logging
import os
import datetime

logger = None

# Custom log printing
# Please refer to: https://docs.python.org/3/howto/logging.html#configuring-logging
def loginit():
    global logger
    now = datetime.datetime.now()
    log_file_name = 'extern_{}.log'.format(now.strftime("%Y-%m-%d_%H-%M-%S"))
    final_log_level = int(os.getenv('ENV_LOG_LEVEL'))
    logger = logging.getLogger('extern')
    formatter = logging.Formatter('%(asctime)s - %(pathname)s[line:%(lineno)d] - %(levelname)s: %(message)s')
    logger.setLevel(final_log_level)
    if int(os.getenv('ENV_SAVE_LOG')):
        final_log_path = os.path.join(os.getenv('ENV_LOG_PATH'), log_file_name)
        fh = logging.FileHandler(final_log_path)
        fh.setLevel(final_log_level)
        fh.setFormatter(formatter)
        logger.addHandler(fh)
    ch = logging.StreamHandler()
    ch.setLevel(final_log_level)
    ch.setFormatter(formatter)
    logger.addHandler(ch)

#extDataView Keys all 3 items
filter = 'filter'
rekeylog = 'rekeylog'
finalanalysis = 'finalanalysis'

#DiagPacketType all 13 items
LOG_PACKET = 'LOG_PACKET'
EVENT      = 'EVENT'
NV_ITEM    = 'NV_ITEM'
DEBUG_MSG  = 'DEBUG_MSG'
REQUEST    = 'REQUEST'
RESPONSE   = 'RESPONSE'
SUBSYS_REQUEST = 'SUBSYS_REQUEST'
SUBSYS_RESPONSE = 'SUBSYS_RESPONSE'
SUBSYSV2_REQUEST = 'SUBSYSV2_REQUEST'
SUBSYSV2_IMMEDIATE_RESPONSE = 'SUBSYSV2_IMMEDIATE_RESPONSE'
SUBSYSV2_DELAYED_RESPONSE = 'SUBSYSV2_DELAYED_RESPONSE'
QTRACE = 'QTRACE'
QSH_METRIC = 'QSH_METRIC'

#DiagIdFilterItem all 3 items
idOrName = 'idOrName'
regexFilter = 'regexFilter'
summaryRegexFilter = 'summaryRegexFilter'

# The log you want to get from qc log file should be placed here.
xx_service_Filter = {
    #key DiagPacketType
    DEBUG_MSG:[
        #DiagIdFilterItem     DiagIdFilterItem_value
        [idOrName,            'xx/xx']
    ],
    QTRACE:[
        #DiagIdFilterItem     DiagIdFilterItem_value
        [idOrName,            'xx/xx']
    ]
}

# Introduction of demo_initial_analysis
#
# This is the callback function
# It should be placed in the list[1], list[0] is regular expression
#
# arg0: current_qxlog, it is a dictionary, it is qxdm log
# keys are as follows:
#                   parsedText
#                   packetId
#                   timeStampString
#                   subscriptionId
#                   packetName
#                   summaryText
#                   qdssAtid
#                   diag_packet_type
# arg1: re_str, it is list[0], regular expression
# arg2: re_result, it is return value of re.findall(re_str, current_qxlog), it maybe a string or tuple
# arg3: analysis, it is a list, you can append analysis result to analysis[]
def demo_initial_analysis(current_qxlog:dir, re_str:str, re_result, analysis:list):
    logger.debug(str(current_qxlog))
    logger.debug(current_qxlog['summaryText'])
    logger.debug(str(re_str))
    logger.debug(str(re_result))
    analysis.append(len(analysis) + 1)
    logger.debug(str(analysis))

# The log you want to grep should be configed by regular expression in list[0]
# The callback function should be configed in list[1]
xx_service_log_grep = [
    [r'xx=([0-9])', demo_initial_analysis],
    [r'xxxx=[0-9], xxxxxx=([0-9])', demo_initial_analysis]
]

# Introduction of SS_final_analysis
#
# This is the callback function
# It should be placed in key finalanalysis
#
# arg0: analysisAll, it is a list, it contains all the analysis in this view
def SS_final_analysis(analysisAll):
    logger.debug(str(analysisAll))

# This function was called by tool, function name should not be changed.
def extDataView():
    loginit()
    view = {
        'xx_service': {
            filter:xx_service_Filter,
            rekeylog:xx_service_log_grep,
            finalanalysis:SS_final_analysis
        }
    }
    return view
```